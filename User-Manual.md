# User Manual

## Table of Contents

1. [Introduction](#introduction)  
2. [System Requirements](#system-requirements)  
   2.1 [Hardware Requirements](#hardware-requirements)  
   2.2 [Software Requirements](#software-requirements)  
3. [Installation](#installation)  
   3.1 [Local Setup](#local-setup)  
   3.2 [Docker Compose Setup](#docker-compose-setup)  
4. [Configuration](#configuration)  
   4.1 [Environment Variables](#environment-variables)  
5. [Running the Service](#running-the-service)  
6. [User Interface Guide](#user-interface-guide)  
   6.1 [Login and Profile Configuration](#login-and-profile-configuration)  
   6.2 [Uploading Items](#uploading-items)  
   6.3 [Browsing Trend Feed](#browsing-trend-feed)  
   6.4 [Viewing Recommendations](#viewing-recommendations)  
7. [Key Features](#key-features)  

---

## Introduction

This user manual provides comprehensive guidance for installing, configuring, and using the **Multimodal Fashion Recommendation System** (v1.0.0). Built with Python 3.12, Flask, and Docker, this production-ready system analyzes uploaded fashion items and suggests complementary outfit combinations based on style, color, category, and user-defined preferences.


## System Requirements

### 2.1 Hardware Requirements

- **CPU**: Quad-core processor or better  
- **Memory**: 8 GB RAM minimum  
- **Storage**: 5 GB free disk space  
- **Network**: Broadband internet connection (for external API calls and trend updates)

### 2.2 Software Requirements

- Python 3.12  
- Docker 20.x or later (if using Docker Compose)  
- Docker Compose 1.29.x or later  
- Git  
- Web browser

## Installation

### 3.1 Local Setup

1. Clone the repository:  
   ```bash
   git clone https://github.com/CankayaUniversity/ceng-407-408-2024-2025-Multimodal-RAG-Based-Product-Recommendation-System.git
   cd ceng-407-408-2024-2025-Multimodal-RAG-Based-Product-Recommendation-System

2. Create and activate a Python virtual environment:
   ```bash
   python -m venv .venv
   .venv/Scripts/activate

3. Install Python dependencies:
    ```bash
   pip install -r requirements.txt

### 3.2 Docker Compose Setup
1. Ensure Docker and Docker Compose are installed.

2. From the project root, run:

   ```bash
   docker-compose up --build

## Configuration

### 4.1 Environment Variables
Create a .env file in the project root (next to docker-compose.yml) with the following entries:

```env
VECTORDB_API=<your_vectordb_api_key>
VECTORDB_URL=<vector_database_url>
NEWS_API_KEY=<news_api_key>
RAPIDAPI_KEY=<rapid_api_key>
MONGO_URL=<mongo_connection_string>
MONGO_USERNAME=<db_username>
MONGO_PASSWORD=<db_password>
MONGO_DB_NAME=<db_name>
GOOGLE_API_KEY=<google_api_key>
MONGO_URL_COMBINED=<combined_mongo_url>
PORT=<server_port>

   ```
   _Note_: This file is not tracked by Git for security reasons.

## Running the Service
   After configuring environment variables, you can start all services simply by running the PowerShell script:

   ```bash
   .\start.ps1
   ```

   This will launch the model service, backend API, and frontend UI in sequence.
   Once running, the services will be available at:

   - Model Service: http://localhost:3002
   - Backend API: http://localhost:3001
   - Frontend UI: http://localhost:3000

   Internal communication between services uses Docker network aliases (e.g., http://model_service:3002).

   To stop the services, press Ctrl+C in the PowerShell window, or run:

   ```bash
   docker-compose down
   ```

## User Interface Guide

### 6.1 Login and Profile Configuration

Navigate to http://localhost:3000.

- Register: Create an account using your email and a password.
- Preferences: In your profile settings, select your fashion taste.

### 6.2 Uploading Items

From the chat screen, click Upload Item.

- Choose an image file of the fashion item.
- Optionally classify the item into a category.
- Click Submit to process.

### 6.3 Browsing Trend Feed

The homepage displays the Trend Feed, showcasing popular items and outfit combinations.

- Scroll to explore real-time displayed collections.
- Click on any trend combination to view the corresponding article.

### 6.4 Viewing Recommendations

- After uploading an item, wait for the response from the chatbot.
- The system will list suggested outfits with images and style notes.

## Key Features
- **Smart Combination Suggestions:** AI-driven inference combining multimodal inputs (image and text).
- **Personalized Fashion Taste:** Customizable user profiles to guide preference-based suggestions.
- **Trend Feed:** Live update of trending styles, powered by external real-time style datasets.