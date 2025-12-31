
#  VidEdu - AI-Powered Python Learning Platform  

##  Overview  
VidEdu is an **AI-driven Python learning platform** that automatically generates **educational videos**, **adaptive quizzes**, and **learning insights**. It creates **tutorials with animations, scripts, and voice narration** to make Python learning interactive and effective.

---


**Demo Video**  
https://drive.google.com/file/d/1kyk3AmCIUy7WD1mPUaF7-VpP0RLICYcl/view?usp=sharing 


##  Features  

###  AI-Generated Tutorial Videos
- Automatically generates **Python concept explanations**
- Uses **Manim** for animated visualizations
- Converts scripts to voice narration using **gTTS**
- Produces a complete **video lesson** end-to-end

###  Adaptive Quizzes & Assessments
- Topic-wise quiz generation
- Adaptive difficulty based on learner responses
- Performance tracking and feedback

###  Personalized Learning Paths
- Dynamically generates learning paths based on:
  - User progress
  - Quiz performance
  - Topic mastery level
- Guides learners step-by-step through Python concepts


###  Peer Collaboration
- Discussion forums for topic-wise interaction
- Peer learning and collaboration support
- Enables knowledge sharing among learners

###  Learner Dashboard
- Centralized view of:
  - Completed topics
  - Quiz scores
  - Learning progress
- Helps learners track improvement over time

###  AI Chatbot Assistance
- Provides instant help for Python-related doubts
- Context-aware responses based on learning progress


---



##  Running the Application Locally  

To run the project on your local machine, follow these steps:

### **1. Prerequisites**  
- **Python 3.8 or higher**  
- **FFmpeg** (for video/audio processing)  

### **2. Clone the Repository**  
```bash
git clone https://github.com/navanthiga/gdg_final.git
cd backend
cd content_generator
```

### **3. Set Up Environment**  
Create a `.env` file in the project root and add your **Gemini API key**:  
```
GEMINI_API_KEY=your_api_key_here
```
Also Add your **Gemini API key** in config.py : 

### **4. Install Required Dependencies**  
Download the `requirements.txt` file and install dependencies:  
```bash
pip install -r requirements.txt
```


### **5. Run the Application**  
```bash
streamlit run main.py
```
This will launch the web app at **http://localhost:8501**.

---



##  How It Works  

1. **User selects a Python topic.**  
2. **Gemini API generates a tutorial script.**  
3. **Manim creates animations.**  
4. **gTTS generates voice narration.**  
5. **MoviePy merges video & audio.**  
6. **Streamlit serves the final output.**  
7. **Users take adaptive quizzes & track progress.**  

**Component Breakdown:**

| Component        | Function |
|-----------------|----------|
| **Gemini API**  | Generates Python tutorial script |
| **Manim**       | Creates animations |
| **gTTS**        | Converts text to speech |
| **MoviePy**     | Merges video & audio |
| **Streamlit**   | Runs the web interface |
| **SQLite** | User data & progress storage |

---



##  FAQ  

**Q: The app isn’t running! What should I do?**  
A: Make sure you installed `requirements.txt`, have `FFmpeg`, and set up the `.env` file correctly.  

**Q: ngrok link expired. How can I get a new one?**  
A: Restart ngrok by running `ngrok http 8501` again.  

**Q: How do I get my Gemini API key?**  
A: Sign up on Google AI’s Gemini API portal and generate a key.
