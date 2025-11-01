FROM python:3.12-slim

# Prevents Python from writing pyc files.
ENV PYTHONDONTWRITEBYTECODE=1

ENV PYTHONUNBUFFERED=1

WORKDIR /app

# Copy the source code into the container.
COPY . /app/

# Download dependencies
RUN pip install --default-timeout=300 --no-cache-dir -r requirements.txt

# Expose the port that the application listens on.
EXPOSE 5000

# Run the application.
CMD ["python", "main.py"]
