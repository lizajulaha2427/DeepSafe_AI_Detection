
FROM python:3.9-slim

WORKDIR /app

ENV PIP_DEFAULT_TIMEOUT=300
ENV PIP_RETRIES=10
ENV PYTHONUNBUFFERED=1

# Install system dependencies
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
    git \
    wget \
    libgomp1 \
    && apt-get clean && \
    rm -rf /var/lib/apt/lists/*

# Upgrade pip tools
RUN pip install --no-cache-dir --timeout=300 --retries=10 \
    --upgrade pip "setuptools<70" wheel

# Install DeepSafe SDK
COPY sdk/ /app/sdk/
RUN pip install --no-cache-dir --timeout=300 --retries=10 /app/sdk/

# Install OpenCV required by deepsafe_sdk.video
RUN python -m pip install --no-cache-dir \
    --timeout=300 \
    --retries=10 \
    opencv-python-headless==4.10.0.84

# Verify OpenCV
RUN python -c "import cv2; print('OpenCV installed:', cv2.__version__)"

# Install PyTorch CPU version
RUN pip install --no-cache-dir --timeout=300 --retries=10 \
    torch==2.0.1 \
    torchvision==0.15.2 \
    --index-url https://download.pytorch.org/whl/cpu

# Install model dependencies
COPY models/image/universalfakedetect/requirements.txt /app/requirements.txt

RUN pip install --no-cache-dir --timeout=300 --retries=10 \
    -r /app/requirements.txt

# Verify OpenCV again after all dependencies
RUN python -c "import cv2; print('OpenCV final check:', cv2.__version__)"

# Copy model files
COPY models/image/universalfakedetect/ /app/model/

WORKDIR /app/model

# Clone UniversalFakeDetect
RUN git clone https://github.com/WisconsinAIVision/UniversalFakeDetect.git universalfakedetect && \
    mkdir -p universalfakedetect/pretrained_weights

# Download CLIP model weights
RUN mkdir -p /root/.cache/clip && \
    (wget -O /root/.cache/clip/ViT-L-14.pt \
    https://huggingface.co/siddharthksah/DeepSafe-weights/resolve/main/universalfakedetect/ViT-L-14.pt \
    || wget -O /root/.cache/clip/ViT-L-14.pt \
    https://openaipublic.azureedge.net/clip/models/b8cca3fd41ae0c99ba7e8951adf17d267cdb84cd88be6f7c2e0eca1737a03836/ViT-L-14.pt)

# Download FC weights
RUN wget -O universalfakedetect/pretrained_weights/fc_weights.pth \
    https://huggingface.co/siddharthksah/DeepSafe-weights/resolve/main/universalfakedetect/fc_weights.pth \
    || wget -O universalfakedetect/pretrained_weights/fc_weights.pth \
    https://github.com/WisconsinAIVision/UniversalFakeDetect/raw/main/pretrained_weights/fc_weights.pth

ENV MODEL_PORT=5004
ENV USE_GPU=false
ENV PRELOAD_MODEL=false
ENV MODEL_TIMEOUT=600

EXPOSE 5004

CMD ["deepsafe", "serve", "--manifest", "model.yaml"]
