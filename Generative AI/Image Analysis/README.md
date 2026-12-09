# \# Generative AI — Image Analysis

# 

# \## Overview

# 

# This project demonstrates the use of multimodal Large Language

# Models (LLMs) for automated image analysis and content moderation

# in a vehicle marketplace.

# 

# Developed as part of the MBA in Data Engineering at FIAP.

# 

# \## Objective

# 

# Identify potential marketplace policy violations in vehicle

# advertisements through automated image analysis.

# 

# \## Technologies

# 

# \- Python

# \- OpenAI API (GPT-4.1 Mini)

# \- Google Colab

# \- Pillow (PIL)

# \- Requests

# \- Base64

# \- JSON

# 

# \## Implementation

# 

# 1\. Load images from external URLs.

# 2\. Resize and encode images in Base64.

# 3\. Structure prompts using Prompt Engineering.

# 4\. Analyze images using multimodal models.

# 5\. Identify unauthorized contact information.

# 6\. Return structured classifications in JSON.

# 

# \## Output

# 

# The model returns three fields:

# 

# \- `flg\_suspeito`: Image classification.

# \- `comentario`: Classification justification.

# \- `descricao`: Image description.

# 

# \## Academic Context

# 

# \- Institution: FIAP

# \- Program: MBA in Data Engineering

# \- Course: Generative AI and Database Systems

