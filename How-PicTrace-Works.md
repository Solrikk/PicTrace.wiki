# Wiki: How PicTrace Works

Welcome to the PicTrace Wiki! Here I outline the core functionalities and components that make PicTrace a powerful and efficient image matching platform.

## Table of Contents
1. [Introduction](#introduction)
2. [Core Technologies](#core-technologies)
3. [System Architecture](#system-architecture)
4. [Modules and Components](#modules-and-components)
5. [Image Matching Process](#image-matching-process)
6. [Asynchronous Processing](#asynchronous-processing)
7. [API Endpoints](#api-endpoints)
8. [Frontend Functionality](#frontend-functionality)
9. [Deployment](#deployment)
10. [Contributing](#contributing)

## Introduction
PicTrace is a highly efficient image matching platform leveraging cutting-edge technologies such as OpenCV, TensorFlow, FastAPI, and more. It allows users to upload images directly or via URLs, quickly scanning a vast database to find similar images. Asynchronous processing ensures smooth and fast visual search, enhancing the user experience.

## Core Technologies
### Python Libraries
- **FastAPI**: For creating web applications and handling HTTP requests with asynchronous support.
- **aiohttp**: For making asynchronous HTTP requests.
- **OpenCV (cv2)**: For advanced image processing.
- **numpy**: For handling multi-dimensional arrays along with OpenCV.
- **scikit-image**: Particularly for the `structural_similarity` function to compare image similarity.

### Deep Learning
- **TensorFlow**: Used for deep learning operations, particularly with the ResNet50 model for feature extraction.

### AWS S3
- **boto3**: For interacting with AWS S3 to store and retrieve images.

## System Architecture
PicTrace’s architecture consists of several interacting components:

1. **Frontend**: Built using HTML, CSS, and JavaScript, it allows users to upload images and view results.
2. **Backend**: Built using FastAPI, it handles image uploads, processing, and querying the database.
3. **Image Processing Engine**: Utilizes OpenCV, TensorFlow, and scikit-image for image similarity calculations.
4. **Storage**: AWS S3 bucket is used for storing uploaded images.
5. **Asynchronous Processing**: Uses aiohttp and FastAPI’s async capabilities for smooth and efficient processing.

## Modules and Components
### Frontend
The frontend consists of the following files:
- **`templates/upload_form.html`**: HTML form for uploading images.
- **`static/enhanced_styles.css`**: CSS for styling the frontend.
- **`static/scripts.js`**: JavaScript handling the form submission and displaying results.
- **`static/neural_canvas.js`**: JavaScript for a neural canvas background effect.

### Backend
The backend includes:
- **`main.py`**: Main application logic, including endpoint definitions.
- **`image_utils.py`**: Image processing utilities.
- **`classification_utils.py`**: Utilities for classifying images based on their content.

## Image Matching Process
1. **Image Upload**: Users can upload an image via the frontend form.
2. **Hash Generation**: The server generates a unique hash for the uploaded image using `hashlib`.
3. **Image Storage**: The image is stored on the server and uploaded to an AWS S3 bucket using `boto3`.
4. **Feature Extraction**: Features from the image are extracted using the ResNet50 model.
5. **Similarity Comparison**: The features are compared against a database of images to find similar ones using cosine similarity.

## Asynchronous Processing
PicTrace leverages asynchronous processing to handle image uploads and feature extraction efficiently. Using `async/await` syntax in FastAPI and aiohttp ensures non-blocking operations, which results in faster response times and better scalability.

## API Endpoints
- **GET /**: Serves the upload form.
- **POST /upload/**: Handles image uploads and returns similar images.
- **GET /uploads/{image_hash}.jpg**: Serves the uploaded image by its hash.

## Frontend Functionality
The frontend handles user interactions through JavaScript. When an image is uploaded:
- **Form Submission**: JavaScript intercepts the form submission and uploads the image via an asynchronous POST request.
- **Displaying Results**: Upon receiving a response, the frontend dynamically updates the page to display the uploaded image and similar images.

## Deployment
To deploy PicTrace:
1. **Clone the Repository**: `git clone https://github.com/Solrikk/PicTrace.git`
2. **Set Up a Virtual Environment**: `python -m venv venv && source venv/bin/activate`
3. **Install Dependencies**: `pip install -r requirements.txt`
4. **Run the Server**: `python main.py`

Visit `http://127.0.0.1:8000` to access the application.

## Contributing
I welcome contributions! You can help by reporting issues, submitting pull requests, or suggesting new features. Please see my [Contributing Guidelines](https://github.com/Solrikk/PicTrace/blob/main/CONTRIBUTING.md) for more details.