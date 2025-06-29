1. File Upload Module
* Handles PDF drag & drop and file selection
* Converts files to Base64 and uploads to Supabase Storage
* Records metadata in Supabase Database

2. AI Analyzer Module (Gemini API)
* Sends base64-encoded PDFs to the Gemini API
* Prompts Gemini with structured instructions to improve CV content
* Parses Gemini's JSON response and updates the database with enhanced results

3. Formatter & Export Module
* Displays improved content to the user
* Allows exporting in various formats (e.g. HTML/PDF)

4. Auth & Data Persistence Module (Supabase)
* Authenticates users
* Associates uploaded documents with user accounts
* Maintains history of document enhancements

5. Backup Module
* Sends uploaded documents to S3 for permanent storage (non-blocking)