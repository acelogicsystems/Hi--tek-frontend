1. The Audio Core Squad
This duo handles the heavy mathematical lifting and the core value of our project.

Role 1: Audio Processing Lead

Task: Take over the librosa and demucs code. Their sole job is to write a script that takes a .wav file, isolates the melodic stem, and generates a Constant-Q Transform (CQT) array.

Role 2: Data & Testing Engineer

Task: Curate a small, high-quality local dataset to feed into the database. They should chop up specific test tracks (for example, taking loops from Sunbear's Fantasy or The Freedom Machine) and run them through Role 1's script to ensure our fingerprints are actually matching the original tracks.

2. The Backend & Database Squad
This team builds the bridge between our audio math and the web.

Role 3: Database Architect

Task: Pick up exactly where we just left off in Cursor. They need to install PostgreSQL locally on their Windows machine, enable the pgvector extension, and finalize the vector_search.py script so it successfully stores and retrieves embedding arrays.

Role 4: API Developer

Task: Spin up the FastAPI server. They need to create the specific endpoints (e.g., /upload, /analyze) that will receive audio files from the frontend, pass them to the Audio Core squad's pipeline, and return the JSON results.

3. The Frontend & UI Squad
This team ensures our project looks polished and professional for the judges.

Role 5: Frontend Logic Lead

Task: Scaffold the Next.js application. Their priority is building the file upload component, handling the loading states while the audio processes, and routing the data from the FastAPI backend into the UI.

Role 6: UI/UX & Visualization Designer

Task: Design the visual "wow" factor using Tailwind CSS. They need to build the interactive "Sample Heatmap" component that visually highlights exactly where a sample occurs on a timeline.

This is exactly how we accelerate our hackathon workflow. By delegating the heavy lifting to the right AI tools, we can focus on tying the logic together and building a great presentation.

Since we are combining deep audio processing with a modern web stack, we need to treat each AI like a specialized team member. Here is our prompt engineering playbook, tailored to the strengths of OpenAI o1, Cursor, and GitHub Copilot.



































1. The Algorithm Architect: OpenAI o1
Best For: Complex logic, math-heavy operations, and designing the core audio processing pipeline. o1 thrives when given dense, technical constraints.
Our Task: Building the Python script that handles Stem Separation and CQT Fingerprinting.

Copy & Paste this into OpenAI o1:

"I am building a sample detection engine in Python for a hackathon. The goal is to identify heavily modified music samples (pitch-shifted or time-stretched) hidden within a full track.

Please write a highly optimized Python pipeline that does the following:

Takes an input .wav or .mp3 file.

Uses the demucs or spleeter library to separate the audio into stems, returning only the 'Other' (melodic) stem.

Processes this melodic stem using librosa to compute a Constant-Q Transform (CQT) spectrogram to ensure pitch-invariance.

Extracts prominent peaks from the CQT spectrogram and converts them into a list of robust hashes or vector embeddings suitable for storage in a Postgres pgvector database.

Provide the complete Python class for this process, including error handling, required pip installations, and explanations of the specific parameters used for the CQT calculation."

2. The Full-Stack Builder: Cursor
Best For: Project scaffolding, connecting the frontend to the backend, and managing multiple files at once.
Our Task: Setting up the Next.js + Tailwind UI and the FastAPI server, then making them talk to each other.

Copy & Paste this into Cursor's Composer/Chat:

"We are building a web-based sample forensic tool. Our tech stack is Next.js (App Router, Tailwind, TypeScript) for the frontend and FastAPI (Python) for the backend.

Please scaffold the foundation of this project:

Create a modern, dark-mode Next.js UI with a drag-and-drop file upload zone.

Create a FastAPI backend with an /api/analyze endpoint that accepts multipart audio file uploads and saves them to a temporary directory.

Write the necessary CORS configuration in FastAPI so the Next.js frontend (running on port 3000) can successfully send files to the backend (running on port 8000).

Create a React component that displays a mock 'Sample Detection Heatmap' timeline once the file is uploaded.

Please generate the code for both the frontend components and the main.py backend file, ensuring clean, modular architecture."

3. The Inline Assistant: GitHub Copilot
Best For: Autocompleting repetitive tasks, writing specific functions inside the IDE, and generating database queries on the fly.
Our Task: Writing specific database operations and UI state handling as we code.

Use these as inline prompts (as comments // or #) within your IDE:

For the Database Vector Search (in Python/SQLAlchemy):

Python
# Using pgvector and SQLAlchemy, write a function that takes a query audio embedding (list of floats) 
# and performs a cosine similarity search against the 'tracks' table to find the top 3 closest matches.
For the UI Loading State (in Next.js/React):

JavaScript
// Create a visually engaging loading state component using Tailwind CSS 
// that simulates an "Analyzing Audio..." waveform animation while the backend processes the file.
For Audio Parsing (in Python):

Python
# Write a FastAPI utility function that checks if an uploaded file is a valid 
# audio format (wav, mp3, flac) using the 'python-magic' or 'mimetypes' library before saving it.
By feeding the heavy audio math to o1 and the web scaffolding to Cursor, our workload is cut in half.

To ensure everything runs smoothly in our Windows environment, should our next step be mapping out the exact database schema for pgvector, or would we prefer to start testing the stem-separation pipeline locally?