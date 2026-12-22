# AI Shopping Agent

An AI-powered shopping assistant that helps users search for products, filter results based on price and ratings, and place orders through a conversational interface.

## Features

- **Product Search:** Search for products using natural language queries.
- **Product Filtering:** Filter products based on price and ratings.
- **Order Placement:** Place orders directly through the chat interface.
- **Database Persistence:** Store order information in SQLite.
- **Conversational Interface:** Interact with the shopping agent through Streamlit.
- **Docker Support:** Run the application using Docker Compose with persistent database storage.

## Tech Stack

- **Language:** Python
- **AI Framework:** LangChain
- **LLM Provider:** Groq
- **Frontend:** Streamlit
- **Database:** SQLite
- **Containerization:** Docker, Docker Compose


## Setup and Run

### 1. Clone the repository

```bash
git clone https://github.com/divyaallam191-arch/shopping-ai-agent
cd shopping-agent
```

### 2. Configure environment variables

Create a `.env` file in the project root:

```env
GROQ_API_KEY=your_groq_api_key
```

### 3. Run using Docker Compose

```bash
docker compose up --build
```

### 4. Access the application

Open your browser and visit:

```text
http://localhost:8501
```

## Database

The application uses SQLite to store order information.

The database is maintained at:

```text
/app/resources/store.db
```

Docker Compose uses persistent storage so that order data remains available across container restarts.

## Usage

Start a conversation with the shopping assistant and try queries such as:

- Search for a product.
- Find products under a specified price.
- Show products with ratings above 4.
- Place an order for a selected product.
