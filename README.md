
# ContractCoach

AI-driven contract negotiation and coaching tool

## Getting Started

1. Clone the repository
2. Install dependencies with `pip install -r requirements.txt`
3. Run the application with `gunicorn -w 4 -b 0.0.0.0:$PORT app:app`
4. Access the application at <http://localhost:5000/>

## Environment Variables

* `PORT`: The port to run the application on (default: 5000)

## Running with Docker

1. Build the Docker image with `docker build -t contractcoach .`
2. Run the Docker container with `docker run -p 5000:5000 contractcoach`
