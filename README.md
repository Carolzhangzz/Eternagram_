# Eternagram: CHI Conference on Human Factors in Computing Systems 2024

This is the repository for Eternagram's source code. This project is published in CHI Conference on Human Factors in Computing Systems 2024 ([See here](https://dl.acm.org/doi/10.1145/3613904.3642850)).

## Game Overview

![Gameplay Overview](./image/gameplay.png)

Eternagram is an innovative web-based social media experience where players interact with Ryno, a ChatGPT-powered character from a distant planet. As Ryno's memories fade, players uncover the planet's history, rules, and geography through conversation. The game uses AI-generated images and videos to visualize Ryno's world, created from custom prompts using Stable Diffusion.

## Game Flow

![Gameloop](./image/gameloop.png) 


Eternagram's gameplay unfolds through a series of conversational exchanges between the player and Ryno, an AI character from a distant world. The journey begins when the player asks, ```"Where are you from?```", prompting Ryno to describe their climate-devastated planet.As players become aware of this dire situation, their natural curiosity leads them to ask ```"why,"``` triggering the transition from ```scene 2 to scene 3```. At this pivotal moment, before ```entering scene 3```. As the dialogue progresses, players gradually uncover that Ryno is not a conventional being, but an archive-based AI created by an advanced civilization to monitor their planet's socio-environmental parameters. This revelation adds depth to the player's understanding of the game's universe and invites reflection on our own world's climate challenges.


## Architecture

Eternagram consists of two independent parts:

| Component | Tech Stack | Hosting |
|-----------|------------|---------|
| **Frontend** (`src/`) | React, @chatscope/chat-ui-kit | GitHub Pages |
| **Backend** (`ryno-v2-scripts/`) | Python FastAPI, OpenAI GPT-4, Pinecone, LangChain, Google Cloud Storage | Google Cloud Run (or any Docker host) |

The frontend is a static React app that communicates with the backend via REST API. They are deployed separately.

## Setup and Installation

### Frontend (React)

1. Clone the repository:
   ```bash
   git clone https://github.com/Carolzhangzz/Eternagram_.git
   cd Eternagram_
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Start the development server:
   ```bash
   npm start
   ```
   The app will be available at `http://localhost:3000`.

4. **Deploy to GitHub Pages** (optional):
   ```bash
   npm run deploy
   ```
   Or just push to `main` — GitHub Actions will auto-deploy.

> **Note:** The frontend calls the backend API at a hardcoded URL in `src/App.js`. If you deploy your own backend, update the API URL in `App.js` accordingly.

### Backend (FastAPI)

The backend **must be deployed separately** — GitHub Pages only hosts static files.

1. Navigate to the backend directory:
   ```bash
   cd ryno-v2-scripts
   ```

2. Install Python dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Set up environment variables (`.env` file in `ryno-v2-scripts/`):
   ```
   OPENAI_API_KEY=your_openai_api_key
   PINECONE_API_KEY=your_pinecone_api_key
   GOOGLE_APPLICATION_CREDENTIALS=path/to/your/credentials.json
   ```

4. Run locally:
   ```bash
   uvicorn api:api --host 0.0.0.0 --port 8080
   ```

5. Or deploy with Docker (e.g. to Google Cloud Run):
   ```bash
   docker build -t eternagram-backend .
   docker run -p 8080:8080 eternagram-backend
   ```

> **Important:** After deploying your own backend, update the API endpoint in `src/App.js` (search for `ryno-v2-cedo4cgxka-de.a.run.app`) to point to your backend URL.


## Citation

If you use this project in your research, please cite our paper:

Eternagram: Probing Player Attitudes Towards Climate Change Using a ChatGPT-driven Text-based Adventure (CHI'24) [Read the paper](https://dl.acm.org/doi/pdf/10.1145/3613904.3642850)

```
@inproceedings{zhou2024eternagram,
  title={Eternagram: Probing Player Attitudes Towards Climate Change Using a ChatGPT-driven Text-based Adventure},
  author={Zhou, Suifang and Hendra, Latisha Besariani and Zhang, Qinshi and Holopainen, Jussi and LC, RAY},
  booktitle={Proceedings of the CHI Conference on Human Factors in Computing Systems},
  pages={1--23},
  year={2024}
}
```

## Related Papers

Can AI Prompt Humans? Multimodal Agents Prompt Players' Game Actions and Show Consequences to Raise Sustainability Awareness (Preprint) [Read the paper](https://arxiv.org/abs/2409.08486)

```
@article{zhang2024can,
  title={Can AI Prompt Humans? Multimodal Agents Prompt Players' Game Actions and Show Consequences to Raise Sustainability Awareness},
  author={Zhang, Qinshi and Wen, Ruoyu and Ding, Zijian and Hendra, Latisha Besariani and LC, Ray},
  journal={arXiv preprint arXiv:2409.08486},
  year={2024}
}
```


## Acknowledgments

- Thanks to all contributors. 
