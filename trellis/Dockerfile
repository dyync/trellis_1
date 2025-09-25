# frontend/Dockerfile
FROM nvidia/cuda:12.1-runtime-ubuntu22.04

# Set environment variables
ENV PYTHONUNBUFFERED=1
ENV DEBIAN_FRONTEND=noninteractive

# Set working directory
WORKDIR /usr/src/app

# Install system dependencies
RUN apt-get update && apt-get install -y \
    python3 \
    python3-pip \
    python3-venv \
    git \
    wget \
    curl \
    ffmpeg \
    libsm6 \
    libxext6 \
    libxrender-dev \
    libgl1-mesa-glx \
    && rm -rf /var/lib/apt/lists/*

# Create virtual environment
RUN python3 -m venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"

# Upgrade pip
RUN pip install --upgrade pip

# Copy requirements first for better caching
COPY app/requirements.txt .

# Install Python dependencies
RUN pip install --no-cache-dir -r requirements.txt

# Install Gradio and related dependencies
RUN pip install --no-cache-dir \
    gradio==4.8.0 \
    requests==2.31.0 \
    Pillow==10.0.0 \
    numpy==1.24.0 \
    imageio==2.31.0

# Copy application code
COPY app/ .

# Create necessary directories
RUN mkdir -p /tmp /models /usr/src/app/images /usr/src/app/videos /usr/src/app/logs

# Expose port
EXPOSE 7860

# Health check
HEALTHCHECK --interval=30s --timeout=30s --start-period=5s --retries=3 \
    CMD python3 -c "import requests; requests.get('http://localhost:7860')" || exit 1

# Start the application
CMD ["python3", "frontend.py"]