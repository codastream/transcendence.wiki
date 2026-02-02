⚡ FastAPIFastAPI is a modern, high-performance web framework for building APIs with Python 3.8+ based on standard Python type hints.PropertyValueUsed In[[AI Service]]LanguagePythonPort3005Documentation[fastapi.tiangolo.com](https://fastapi.tiangolo.com/)

⚠️ Note: Do not confuse FastAPI (Python) with [[Fastify]] (Node.js).FastAPI is used only for the AI microservice.Fastify is used for the Gateway, Auth, and Game services.

💡 Why FastAPI?We chose FastAPI for the AI microservice because it bridges the gap between web servers and Data Science tools perfectly.Native Python Support: Our AI model uses PyTorch and Stable Baselines3, which are Python-native. FastAPI allows us to serve these models directly without context switching.High Performance: It is one of the fastest Python frameworks available, running on Uvicorn (an ASGI server). This is critical for the AI, which must reply with a move in <50ms.Automatic Documentation: It automatically generates interactive Swagger UI documentation, allowing us to test the AI moves manually in the browser.Data Validation: It uses Pydantic to validate game coordinates automatically. If the Game Service sends a string instead of a number, FastAPI rejects it instantly.

🏗️ Implementation DetailsRequest Validation (Pydantic)Instead of manually checking if ball_x is a number, we define a "Model" (Schema). FastAPI guarantees that the function get_move is only called if the data is valid.Pythonfrom pydantic import BaseModel

# Define the expected data structure
class GameState(BaseModel):
    ball_x: float
    ball_y: float
    paddle_y: float
    opponent_y: float

# The API Endpoint
@app.post("/predict")
async def get_move(state: GameState):
    # 'state' is already validated and converted to the correct types
    action = model.predict([state.ball_x, state.ball_y, ...])
    return {"action": int(action)}
Async ArchitectureThe AI Service uses async and await to handle multiple game requests simultaneously without blocking.Extrait de codesequenceDiagram
    participant Game1 as Game #1
    participant Game2 as Game #2
    participant API as FastAPI
    
    Game1->>API: Request Move
    Game2->>API: Request Move
    Note over API: Handles both concurrently
    API-->>Game1: Return Move
    API-->>Game2: Return Move
📖 API Documentation (Swagger UI)When the AI container is running, FastAPI generates automatic documentation.URL: http://localhost:3005/docsUsage: You can use this page to send fake game coordinates to the AI and see how it responds without running the full frontend.📦 DependenciesThe service relies on the following packages defined in requirements.txt:fastapi - The web framework.uvicorn - The server implementation.pydantic - Data validation.stable-baselines3 - The AI library.Related Pages:[[AI Service]][[Python]][[PPO Algorithm]]