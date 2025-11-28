# C500-Art-History
~

___

This sounds like a fantastic evolution for Classroom 500 (C500). Shifting from CSS Layout to Art History while keeping the core educational architecture (Discord + specialized backend) is a great way to test the platform's versatility.
Using GoLang gives us high concurrency for handling multiple Discord users, Firestore provides a flexible NoSQL structure for storing art periods and user progress, and the Gemini API will act as the dynamic "Art Historian."
Here is a high-level architectural blueprint and the initial code scaffold to get us started.
1. Architectural Overview
 * Interface (Discord): Users interact via slash commands (e.g., /art lesson, /analyze [image]) or direct messages.
 * Brain (Gemini API): Generates lessons, quizzes, and analyzes images of artwork provided by users.
 * Memory (Firestore):
   * users: Tracks student progress/XP.
   * sessions: Stores active learning contexts (e.g., "User is currently studying The Renaissance").
 * Backend (Go): Orchestrates the flow between Discord events, database state, and AI generation.
2. Project Setup
First, create the directory and initialize the Go module.
mkdir c500-art-history
cd c500-art-history
go mod init github.com/yourusername/c500-art-history

You will need to get the following packages:
go get github.com/bwmarrin/discordgo
go get cloud.google.com/go/firestore
go get github.com/google/generative-ai-go/genai
go get google.golang.org/api/option
go get github.com/joho/godotenv

3. The Core Application (main.go)
This file sets up the connections. You will need a .env file with DISCORD_TOKEN, GEMINI_API_KEY, and your Google Cloud credentials set up.

```
package main

import (
	"context"
	"fmt"
	"log"
	"os"
	"os/signal"
	"syscall"

	"cloud.google.com/go/firestore"
	"github.com/bwmarrin/discordgo"
	"github.com/google/generative-ai-go/genai"
	"github.com/joho/godotenv"
	"google.golang.org/api/iterator"
	"google.golang.org/api/option"
)

// Global clients (in a real app, inject these via a struct)
var (
	firestoreClient *firestore.Client
	geminiClient    *genai.GenerativeModel
)

func main() {
	// 1. Load Environment Variables
	if err := godotenv.Load(); err != nil {
		log.Println("No .env file found")
	}

	ctx := context.Background()

	// 2. Initialize Firestore
	// Ensure GOOGLE_APPLICATION_CREDENTIALS is set in env or use option.WithCredentialsFile
	var err error
	projectID := os.Getenv("GOOGLE_PROJECT_ID")
	firestoreClient, err = firestore.NewClient(ctx, projectID)
	if err != nil {
		log.Fatalf("Failed to create Firestore client: %v", err)
	}
	defer firestoreClient.Close()
	fmt.Println("✅ Firestore connected")

	// 3. Initialize Gemini
	geminiKey := os.Getenv("GEMINI_API_KEY")
	gClient, err := genai.NewClient(ctx, option.WithAPIKey(geminiKey))
	if err != nil {
		log.Fatalf("Failed to create Gemini client: %v", err)
	}
	defer gClient.Close()
	
	// Configure the model (Gemini 1.5 Pro is great for Art History analysis)
	geminiClient = gClient.GenerativeModel("gemini-1.5-pro")
	geminiClient.SetTemperature(0.7) // Creative but factual
	geminiClient.SystemInstruction = &genai.Content{
		Parts: []genai.Part{
			genai.Text("You are C500, an expert Art History professor. " +
				"You are engaging, knowledgeable, and focus on visual analysis, historical context, and technique. " +
				"Keep responses concise suitable for Discord chat."),
		},
	}
	fmt.Println("✅ Gemini API connected")

	// 4. Initialize Discord
	discordToken := os.Getenv("DISCORD_TOKEN")
	dg, err := discordgo.New("Bot " + discordToken)
	if err != nil {
		log.Fatalf("Error creating Discord session: %v", err)
	}

	// Register the messageCreate func as a callback for MessageCreate events.
	dg.AddHandler(messageCreate)

	// Open a websocket connection to Discord and begin listening.
	err = dg.Open()
	if err != nil {
		log.Fatalf("error opening connection: %v", err)
	}
	defer dg.Close()

	fmt.Println("✅ C500 Art History Bot is now running. Press CTRL-C to exit.")

	// Wait here until CTRL-C or other term signal is received.
	sc := make(chan os.Signal, 1)
	signal.Notify(sc, syscall.SIGINT, syscall.SIGTERM)
	<-sc
}

// messageCreate is called every time a new message is created on any channel that the authenticated bot has access to.

func messageCreate(s *discordgo.Session, m *discordgo.MessageCreate) {
	// Ignore all messages created by the bot itself
	if m.Author.ID == s.State.User.ID {
		return
	}

	// Simple Command Handler
	if m.Content == "!art" {
		handleArtRequest(s, m)
	}
}

func handleArtRequest(s *discordgo.Session, m *discordgo.MessageCreate) {
	ctx := context.Background()

	// 1. Check Firestore for user context (e.g., what era are they studying?)
	// simpler version: just generate a random fact for now
	prompt := "Tell me a fascinating, lesser-known fact about the Baroque period."

	// 2. Call Gemini
	resp, err := geminiClient.GenerateContent(ctx, genai.Text(prompt))
	if err != nil {
		s.ChannelMessageSend(m.ChannelID, "I'm having trouble recalling my history books...")
		log.Printf("Gemini Error: %v", err)
		return
	}

	if len(resp.Candidates) > 0 && len(resp.Candidates[0].Content.Parts) > 0 {
		responseText := fmt.Sprintf("%s", resp.Candidates[0].Content.Parts[0])
		
		// 3. Send response to Discord
		s.ChannelMessageSend(m.ChannelID, responseText)
		
		// 4. (Optional) Log interaction to Firestore
		_, _, err = firestoreClient.Collection("interactions").Add(ctx, map[string]interface{}{
			"userId":    m.Author.ID,
			"prompt":    prompt,
			"response":  responseText,
			"timestamp": firestore.ServerTimestamp,
		})
		if err != nil {
			log.Printf("Firestore Error: %v", err)
		}
	}
}
```


4. Firestore Data Modeling Strategy
Since we are teaching Art History, the relationships between data are crucial. Here is a proposed schema for Firestore to support the "Classroom" aspect:
 * curriculum (Collection)
   * doc_id: "renaissance_intro"
   * topic: "High Renaissance"
   * difficulty: 1
   * content_goals: ["Understand chiaroscuro", "Identify Da Vinci vs Michelangelo"]
 * students (Collection)
   * doc_id: Discord User ID
   * current_module: "renaissance_intro"
   * xp: 1500
   * inventory: ["Digital Badge: Impressionist", "Item: Paintbrush"]
 * learning_sessions (Collection)
   * This stores the short-term chat history so Gemini "remembers" the conversation.
   * doc_id: Session ID
   * user_id: Discord User ID
   * history: Array of chat turns.
5. Unique "Gemini" Features for Art History
Since we have the Gemini API, we can do things standard bots cannot:
 * Image Analysis (!analyze): A user uploads a photo of a painting. You pass the image binary to Gemini Vision, and it identifies the artist, style, and historical context.
 * Style Transfer Prompts: "Explain the French Revolution to me as if you were Salvador Dali."
 * Debate Simulator: The bot takes on the persona of Picasso, and the user must debate them about Cubism.
Next Step
Would you like me to write the Go function for handling image uploads from Discord so we can feed them into Gemini for art analysis?
