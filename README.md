# 🐾 Poot Games v2

Tiny games. Big joy. ✨

Play solo with Poot (AI) or create rooms to play with friends in real-time!

![Poot the Red Panda](public/red-panda.png)

## 🎮 Games

- **🌍 Country Guesser** - Name all countries starting with a letter
- **🤔 21 Questions** - Classic guessing game with categories  
- **🔗 Word Chain** - Battle the AI or friends! Link words letter by letter

## ✨ Features

- **Two play modes**: Solo vs AI or multiplayer with friends
- **Real-time multiplayer**: Create a room, share a code, play together
- **Theme toggle**: Light (cozy) or Playful (dark) mode
- **Cute mascot**: Poot the Red Panda 🐾

---

## 🚀 Quick Start

### 1. Install dependencies
```bash
npm install
```

### 2. Run locally (solo mode works without Supabase)
```bash
npm run dev
```

### 3. Open http://localhost:5173

---

## 🔗 Enable Multiplayer (Supabase Setup)

For real-time multiplayer, you need a free Supabase account:

### Step 1: Create Supabase Project
1. Go to [supabase.com](https://supabase.com) and sign up (free)
2. Create a new project
3. Wait for it to initialize (~2 minutes)

### Step 2: Create the Rooms Table
Go to **SQL Editor** in Supabase and run:

```sql
-- Create rooms table
CREATE TABLE rooms (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  code VARCHAR(6) UNIQUE NOT NULL,
  game_type VARCHAR(50) NOT NULL,
  host_name VARCHAR(100) NOT NULL,
  guest_name VARCHAR(100),
  status VARCHAR(20) DEFAULT 'waiting',
  game_state JSONB DEFAULT '{}',
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Enable real-time
ALTER PUBLICATION supabase_realtime ADD TABLE rooms;

-- Row level security (allow all for now - tighten for production)
ALTER TABLE rooms ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Allow all operations" ON rooms
  FOR ALL USING (true) WITH CHECK (true);
```

### Step 3: Get Your API Keys
1. Go to **Project Settings** > **API**
2. Copy your **Project URL** and **anon public** key

### Step 4: Configure Environment
Create a `.env.local` file:

```env
VITE_SUPABASE_URL=https://your-project-id.supabase.co
VITE_SUPABASE_ANON_KEY=your-anon-key-here
```

### Step 5: Deploy to Vercel
1. Push to GitHub
2. Import to Vercel
3. Add environment variables in Vercel dashboard:
   - `VITE_SUPABASE_URL`
   - `VITE_SUPABASE_ANON_KEY`
4. Deploy!

---

## 🎨 Themes

Toggle between modes in the header:

- **☀️ Light Mode** - Warm, cozy peach tones
- **✨ Playful Mode** - Dark with vibrant accents

---

## 📁 Project Structure

```
poot-games-v2/
├── public/
│   └── red-panda.png      # Poot mascot
├── src/
│   ├── lib/
│   │   ├── theme.js       # Theme system
│   │   └── supabase.js    # Real-time multiplayer
│   ├── App.jsx            # Main game logic
│   └── main.jsx           # Entry point
├── index.html
├── package.json
└── vite.config.js
```

---

## 🛠 Tech Stack

- **React 18** + **Vite**
- **Supabase** (real-time database)
- **Web Audio API** (sound effects)
- Pure CSS (no frameworks)

---

Made with 🧡 by Poot
