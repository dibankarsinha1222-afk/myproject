
# Use Python as the base image
FROM python:3.12-slim

# Set the working directory
WORKDIR /app

# Copy requirements file
COPY requirements.txt .

# Install dependencies
RUN pip install --no-cache-dir -r requirements.txt

# Copy application source code
COPY app.py .

# Expose application port
EXPOSE 5000

# Start the application
CMD ["python", "app.py"]

docker build -t mywebapp:v1 .

docker run -d -p 5000:5000 --name mycontainer mywebapp:v1
docker ps

docker compose up -d --build
docker compose ps
sudo lsof -i :5000
