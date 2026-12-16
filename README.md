# Yokisha Poudel

**Computer engineer working on AI for healthcare**<br>
Frontend Engineer at Midas Health Services · Kathmandu, Nepal

[Publication](https://doi.org/10.3126/jhce.v1i1.100223) · [Google Scholar](https://scholar.google.com/citations?user=tlk6EDcAAAAJ) · [LinkedIn](https://linkedin.com/in/yokisha) · [Portfolio](https://yokisha-poudel.vercel.app) · [Email](mailto:yokishaa.poudel@gmail.com)

## About Me

I am a computer engineering graduate from Tribhuvan University and a Registered Engineer with the Nepal Engineering Council. My work sits between machine learning research and software people can use: I have published on retinal image segmentation, built health and language AI projects, and I develop hospital software for a living.

I became interested in medical imaging after learning of a patient whose small retinal lesion was missed and later became serious. That question, how to find disease earlier, led to my final-year project and first paper. Working in health technology has kept it in front of me.

I am interested in deep learning for medical images, lesion segmentation, and extending my work from retinal OCT to CT, radiology and pathology.

> **Seeking graduate study in medical imaging AI with a research assistantship, starting Fall 2027.**

## AI and Machine Learning Projects

### Retinal OCT Segmentation
**PyTorch, OpenCV, CVAT** · [Code](https://github.com/Yokisha/oct-segmentation-ynet) · [Report](https://github.com/Yokisha/oct-retinal-segmentation-report) · [Interface](https://github.com/Yokisha/medscan-ai-interface) · [Paper](https://doi.org/10.3126/jhce.v1i1.100223)

Compares U-Net, U-Net++ and a Y-Net variant I designed for segmenting intraretinal fluid (IRF) and diabetic macular edema (DME). The variant shares one encoder and gives each lesion type its own decoder. It had the highest published validation scores, F1 0.8651 and IoU 0.8142, from a single run per model. The later pipeline in the code repository uses different preprocessing and splits, and there U-Net++ scores highest.

<p align="center">
  <img src="assets/ynet.svg" alt="Y-Net variant: one shared encoder with separate decoders for intraretinal fluid and diabetic macular edema" width="85%">
</p>

### OvaRhythm
**TensorFlow, FastAPI, FAISS, Flutter, Firebase** · [Code](https://github.com/Yokisha/ovarythm-app)

Menstrual health app. A two-layer LSTM predicts the next cycle length from the previous five, and a retrieval-based chatbot answers health questions in English and romanized Nepali from 591 question-and-answer pairs.

### Mental Health Chatbot
**Qwen2.5-0.5B, Transformers, scikit-learn** · [Code](https://github.com/Yokisha/mental-health-chatbot)

Retrieval-augmented chatbot that grounds replies in a reference text and checks each message for crisis language before generating anything. Educational prototype.

### PDF Chat
**Sentence Transformers, Hugging Face, Streamlit** · [Code](https://github.com/Yokisha/PDF-Chat-AI-Powered-Document-Assistant)

Answers questions about uploaded documents, lists the pages it searched, and produces summaries. Rebuilt from an open-source app.

### Knowledge Assistant
**Next.js, TypeScript, OpenRouter** · [Code](https://github.com/Yokisha/Knowledge-Assistant-AI-Powered-File-Based-Chat-Agent)

Streaming chat assistant that answers from local Markdown and text files. Extended from an open-source app.

### Smart Transportation Monitoring
**YOLO, ByteTrack, FastAPI, React, LangGraph** · [Code](https://github.com/Yokisha/Smart-Transportation-Monitoring-System-AI-Powered-Traffic-Analytics)

Vehicle detection, tracking and speed estimation with a live dashboard. A modified version of an open-source system by vietanhlee, who built the original system and models. I contributed the English interface, new theme, and setup and test fixes.

### Smaller Machine Learning Projects

- **[Restaurant Recommender](https://github.com/Yokisha/ai-restaurant-recommender):** LightGBM and Gradio app that ranks restaurants by preference and budget. Inspired by a Hanyang University course project.
- **[Student Performance Prediction](https://github.com/Yokisha/student-performance-prediction):** compares five scikit-learn classifiers on 500 records.

## Software Projects

| Project | Description | Tools |
|:--|:--|:--|
| [Midas Dashboard Replica](https://github.com/Yokisha/Midas-Dashboard-Replica) | Hospital dashboard interface recreated during my internship | React, TypeScript |
| [Portfolio](https://github.com/Yokisha/Portfolio) | My personal website | React, TypeScript, Vite |
| [Expense App](https://github.com/Yokisha/Expense-Splitter) | Mobile app for personal finances | Flutter, Supabase |
| [SnapShot](https://github.com/Yokisha/SnapShot-React-Photo-Gallery) | Photo gallery with Flickr search, based on an open-source app by Yog9 | React |
| [Text Manipulator](https://github.com/Yokisha/text-manipulator) | Text formatting and analysis tool | React |
| [Library Management](https://github.com/Yokisha/DBMS-Project) | Desktop app for books and members, sixth-semester database project | Python, SQL Server |
| [Fruits in the Basket](https://github.com/Yokisha/Fruits_in_the_Basket) | Arcade game | Python, Pygame |

## Publication

D. Pyakurel, **Y. Poudel**, S. Prasai, S. Acharya, T. Shrestha, A. K. Rauniyar, "Comparative Study On Optical Coherence Tomography (OCT) Retinal Disease Segmentation," *Journal of Hillside College of Engineering*, vol. 1, no. 1, pp. 115-133, 2026. [doi:10.3126/jhce.v1i1.100223](https://doi.org/10.3126/jhce.v1i1.100223)

**My role:** second author. I proposed the project, designed the Y-Net variant, wrote most of the code and annotated the images with help from teammates.

## Experience

**Frontend Engineer, Midas Health Services** · May 2026 to present<br>
I build healthcare dashboards and hospital management features in React and TypeScript, connected to REST APIs.

**Frontend Engineering Intern, Midas Health Services** · November 2025 to February 2026<br>
I worked on healthcare dashboards and reduced initial page load time by 40%.

## Education

**Bachelor in Computer Engineering, Tribhuvan University** · 2026<br>
Advanced College of Engineering and Management. Ranked 1st in the college batch in the final semester.<br>
Coursework: Artificial Intelligence, Big Data Technologies, Simulation and Modeling.

## Skills

| | |
|:--|:--|
| **Machine learning** | PyTorch, TensorFlow, scikit-learn, Hugging Face, OpenCV, NumPy, FAISS, CVAT |
| **Languages** | Python, C++, SQL, TypeScript, JavaScript, Dart |
| **Software** | FastAPI, React, Flutter, Firebase, Git |
| **Spoken** | Nepali (native), English (professional) |
