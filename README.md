<p align="center">
  <img src="assets/header.svg" alt="Abdul Wasay Syed, AI/ML Engineer. Working products you can open and try." width="100%">
</p>

<p align="center">
  <a href="https://citewise-rag.streamlit.app"><img src="assets/btn-citewise.svg" alt="Try Citewise" height="38"></a>
  <a href="https://emotion-echo-ten.vercel.app"><img src="assets/btn-emotionecho.svg" alt="Try EmotionEcho" height="38"></a>
  <a href="https://sa-wasay125.github.io/roadwarden/"><img src="assets/btn-roadwarden.svg" alt="Try RoadWarden" height="38"></a>
  <a href="https://linkedin.com/in/wasay-syed/"><img src="assets/btn-linkedin.svg" alt="LinkedIn" height="38"></a>
  <a href="mailto:sawasay135@gmail.com"><img src="assets/btn-email.svg" alt="Email" height="38"></a>
</p>

<p align="center">
  <a href="#try-it-in-a-minute"><b>Try it in a minute</b></a> &nbsp;·&nbsp;
  <a href="#live-projects">Live projects</a> &nbsp;·&nbsp;
  <a href="#at-work">At work</a> &nbsp;·&nbsp;
  <a href="#computer-vision">Computer vision</a> &nbsp;·&nbsp;
  <a href="#team-projects">Team projects</a> &nbsp;·&nbsp;
  <a href="#what-would-you-do">Quick quiz</a> &nbsp;·&nbsp;
  <a href="#experience">Experience</a>
</p>

### Hi, I'm Wasay 👋

I'm an AI/ML Engineer at **Smart Softech Services** in Hyderabad. I like building AI that shows how it reached an answer, and that says so when it doesn't know.

I build products end to end: I train or choose the model, write the API and the interface, then put it online so people can use it. So far that has meant a document assistant that names the page behind every fact, a companion that reads your mood inside your own browser, dental X-ray tools that work offline, and a traffic-violation engine that runs on an ordinary CPU.

I finished my B.E. in Computer Science (AI & ML) at Lords Institute of Engineering and Technology in 2026.

## Try it in a minute

Don't take my word for any of this. Pick one and test it yourself, free and without signing up.

| Do this | Watch for this |
|:--|:--|
| 📄 Open **[Citewise](https://citewise-rag.streamlit.app)** and ask its sample policies: *"How do I make a claim under each policy, and by when?"* | One answer from two policies, with a document and page beside each fact |
| 🚫 Now ask it something the documents can't answer: *"Who is the CEO of Apple?"* | It refuses, and shows how weak the best match was |
| 🎭 Open **[EmotionEcho](https://emotion-echo-ten.vercel.app)**, turn on your camera and talk. Then cover the camera. | The mood follows your face, and the guessing stops when it can't see one |
| 🚦 Watch the **[RoadWarden](#computer-vision)** clip below | The car that stops at the line is left alone; the one that runs the red light is caught |

<sub>EmotionEcho downloads its mood models (about 180 MB) on your first visit, so give it a moment.</sub>

## Live projects

<table>
<tr>
<td width="50%" valign="top">

<a href="https://citewise-rag.streamlit.app"><img src="assets/citewise.jpg" alt="Citewise: ask your documents, check every answer" width="100%"></a>

### Citewise

**Multi-document RAG: ask questions across all your PDFs and check every answer.** Policies and contracts are long, and the answer is often spread across several of them. Citewise puts it together, cites each fact by document and page, and checks the citation against the text. If the documents don't say, it refuses instead of guessing.

- 20 of 20 answers correct in its own fact-check suite, median reply 0.9 s
- Searches each document separately, so long ones don't drown out short ones
- Your uploads stay in a private workspace
- 52 automated tests, Docker ready

`FastAPI` `FAISS` `BGE embeddings` `Groq` `Streamlit`

**[▶ Open the app](https://citewise-rag.streamlit.app)** &nbsp;·&nbsp; [Code](https://github.com/sa-wasay125/citewise-rag)

</td>
<td width="50%" valign="top">

<a href="https://emotion-echo-ten.vercel.app"><img src="assets/emotionecho.jpg" alt="EmotionEcho: someone to talk to who notices" width="100%"></a>

### EmotionEcho

**A companion that notices how you look and sound, not just what you type.** Pick one of three buddies, each with their own voice, then type or talk like a video call. It adapts as your mood changes, and notices when you start to feel better.

- Mood is read in your browser, so camera video never leaves your device
- Vision Transformer and audio CNN, trained in PyTorch and exported to ONNX
- No face in view means no guess
- Ends with a short summary of how your mood moved

`PyTorch` `ONNX Runtime Web` `FastAPI` `Gemini` `JavaScript`

**[▶ Open the app](https://emotion-echo-ten.vercel.app)** &nbsp;·&nbsp; [Code](https://github.com/sa-wasay125/emotion-echo)

</td>
</tr>
</table>

<details>
<summary><b>🔍 How Citewise decides whether to answer</b> (click to open)</summary>
<br>

```mermaid
flowchart LR
    Q["Search each PDF<br/>for your question"] --> G1{"Strong enough<br/>match?"}
    G1 -- yes --> A["Write an answer from<br/>those passages only"]
    A --> G2{"Does it answer<br/>the question?"}
    G2 -- yes --> V["Check each citation,<br/>then show the page"]
    G1 -- no --> R["Refuse"]
    G2 -- no --> R
    V ~~~ Z["______"]:::hide
    classDef hide fill:none,stroke:none,color:transparent
```

If nothing in your files matches well enough, the language model is never called. That makes a refusal free, and leaves nothing to make up.

</details>

<details>
<summary><b>🔍 How EmotionEcho reads a mood without sending your video anywhere</b> (click to open)</summary>
<br>

```mermaid
flowchart LR
    subgraph B["Inside your browser"]
        F["Face model<br/>one frame every 10 s"] -- "85%" --> X{"Mood"}
        T["Tone model<br/>your voice in a call"] -- "15%" --> X
    end
    X -- "mood only" --> P["Server tracks how<br/>your mood moves"]
    P --> G["Gemini writes<br/>the reply"]
    W["What you say or type"] --> G
    G ~~~ Z["______"]:::hide
    classDef hide fill:none,stroke:none,color:transparent
```

Your face carries most of the weight, so your tone of voice can tip a close call but never decide alone. In a call, what you say does go to Gemini, so that your buddy can answer.

</details>

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## At work

<table>
<tr>
<td width="42%" valign="top">
<a href="https://sa-wasay125.github.io/wic-download/"><img src="assets/wic.jpg" alt="WIC, the wireless intraoral camera app" width="100%"></a>
</td>
<td valign="top">

### WIC

**A dental camera app with AI that works offline.** Built at Smart Softech Services. Open a panoramic X-ray and it marks possible problems, numbers the teeth, and tells you which tooth each finding is on.

- Detects 12 types of finding and numbers the teeth on panoramic X-rays
- I trained the RF-DETR models in PyTorch and compressed them to INT8 ONNX, so they run on a normal computer and patient images never leave it
- A prototype that a dentist checks, not a diagnostic tool

**[▶ See it and download](https://sa-wasay125.github.io/wic-download/)**

</td>
</tr>
</table>

## Computer vision

<table>
<tr>
<td width="50%" valign="top">
<a href="https://sa-wasay125.github.io/roadwarden/"><img src="assets/roadwarden.gif" alt="RoadWarden confirming triple riding and a red-light jump in its traffic simulator" width="100%"></a>
</td>
<td valign="top">

### RoadWarden

**Traffic-violation detection that would rather stay silent than be wrong.** It checks six violations, from red-light jumps to triple riding, on an ordinary CPU. A person reviews every case.

- Finds 93% of motorcycles on held-out photos of Indian traffic
- Confirms a violation with a statistical test across frames, not a single picture
- Reads number plates, or marks them unread when the frames disagree
- Blurred evidence clips in a tamper-evident ledger

`ONNX Runtime` `OpenVINO` `PyTorch` `FastAPI` `Docker`

**[▶ Open the demo](https://sa-wasay125.github.io/roadwarden/)** &nbsp;·&nbsp; [Code](https://github.com/sa-wasay125/roadwarden)

</td>
</tr>
</table>

<details>
<summary><b>🔍 How RoadWarden avoids false alarms</b> (click to open)</summary>
<br>

```mermaid
flowchart LR
    D["Find and follow<br/>each vehicle"] --> R["Check six<br/>violation rules"]
    R --> E{"Enough<br/>evidence?"}
    E -- "not yet" --> R
    E -- yes --> C["Save a blurred clip<br/>and seal the record"]
    C --> H["A person<br/>decides"]
    H ~~~ Z["______"]:::hide
    classDef hide fill:none,stroke:none,color:transparent
```

In 36 minutes of simulated traffic it raised **1 false alarm, against 1,334** for a simple frame-by-frame detector. That tests the decision logic only: real-road accuracy still has to be measured.

</details>

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Team projects

<table>
<tr>
<td width="42%" valign="top">
<a href="https://github.com/sa-wasay125/Building-Safety-Smoke-Detection"><img src="assets/smokeguard.jpg" alt="SmokeGuard AI home page" width="100%"></a>
</td>
<td valign="top">

### SmokeGuard AI

**Fire and smoke detection from sensors and photos.** My final-year team project of four; I was the **full stack developer**.

- Seven classifiers trained on 62,630 sensor readings
- MobileNetV2 fire classifier (96.98% validation accuracy), and YOLOv8 to mark where the smoke is
- Django web app with separate admin and user portals

`Django` `TensorFlow` `YOLOv8` `scikit-learn` &nbsp;·&nbsp; [Code](https://github.com/sa-wasay125/Building-Safety-Smoke-Detection)

</td>
</tr>
<tr>
<td width="42%" valign="top">
<a href="https://github.com/sa-wasay125/PulmoScanAI"><img src="assets/pulmoscan.jpg" alt="PulmoScan AI logo" width="100%"></a>
</td>
<td valign="top">

### PulmoScan AI

**Screens chest X-rays for tuberculosis and shows where it looked.** Built with a team at the Datanyx hackathon, Hyderabad.

- Small neural network written from scratch in PyTorch
- Grad-CAM heatmap behind every result, with a PDF report
- A research prototype, not a diagnostic tool

`PyTorch` `Grad-CAM` `FastAPI` &nbsp;·&nbsp; [Code](https://github.com/sa-wasay125/PulmoScanAI)

</td>
</tr>
</table>

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## What would you do?

Four problems I ran into while building these. Pick your answer, then click to see mine.

<details>
<summary><b>1. The documents don't contain the answer. What should the AI say?</b></summary>
<br>

**"It isn't in your documents."** Citewise scores how well your files match the question. Below 45%, it stops before calling the language model, so a confident guess never gets written.

</details>

<details>
<summary><b>2. The camera can't find a face, but the microphone still hears a voice. What mood should it show?</b></summary>
<br>

**None.** The voice might belong to someone else in the room. EmotionEcho skips that reading and tells you, because a wrong mood is worse than no mood.

</details>

<details>
<summary><b>3. One video frame shows three people on a motorcycle. Is that a violation?</b></summary>
<br>

**Not yet.** One frame could be a detection error, or a pedestrian standing behind the bike. RoadWarden adds up evidence frame by frame and confirms a case only when a statistical test is satisfied. Then a person decides.

</details>

<details>
<summary><b>4. A dentist's AI assistant is asked for an anaesthetic dose. Should the language model work it out?</b></summary>
<br>

**No.** Language models can get arithmetic wrong, and a dose has to be right. At work I moved that calculation out of the model and into tested code.

</details>

## Experience

| When | Where | What I worked on |
|:--|:--|:--|
| **Feb 2026 – now** | **Smart Softech Services**<br>AI/ML Engineer | Dental X-ray models that run on an ordinary computer, a private LLM assistant for dentists, and the dental module of a hospital information system |
| Dec 2025 – Feb 2026 | **Amazon**<br>AI/ML Engineer (Externship) | A language-processing pipeline for more than 10,000 transcripts, with sentiment and theme analysis |
| Mar – Jul 2025 | **TechZone Software Academy**<br>AI/ML Engineer (Internship) | A multi-agent teaching assistant in LangGraph that writes tests and plans lessons |
| Nov – Dec 2024 | **RAM Infotech**<br>AI/ML Engineer (Internship) | A RAG prototype for insurance policy questions, and a model for claim risk |

## Building now

- **RoadWarden:** getting it ready to test on real, labelled road footage
- **Dental AI:** imaging models and a private LLM assistant for dentists at Smart Softech Services

## Tools I use

| | |
|:--|:--|
| **Language AI** | <img src="assets/tools/langchain.svg" alt="LangChain" height="22"> <img src="assets/tools/langgraph.svg" alt="LangGraph" height="22"> <img src="assets/tools/faiss.svg" alt="FAISS" height="22"> <img src="assets/tools/hugging-face.svg" alt="Hugging Face" height="22"> <img src="assets/tools/ollama.svg" alt="Ollama" height="22"> <img src="assets/tools/qwen.svg" alt="Qwen" height="22"> <img src="assets/tools/gemini.svg" alt="Gemini API" height="22"> <img src="assets/tools/openai.svg" alt="OpenAI API" height="22"> <img src="assets/tools/groq.svg" alt="Groq API" height="22"> |
| **Machine learning** | <img src="assets/tools/python.svg" alt="Python" height="22"> <img src="assets/tools/pytorch.svg" alt="PyTorch" height="22"> <img src="assets/tools/tensorflow.svg" alt="TensorFlow" height="22"> <img src="assets/tools/scikit-learn.svg" alt="scikit-learn" height="22"> |
| **Vision** | <img src="assets/tools/rf-detr.svg" alt="RF-DETR" height="22"> <img src="assets/tools/d-fine.svg" alt="D-FINE" height="22"> <img src="assets/tools/yolo.svg" alt="YOLO" height="22"> <img src="assets/tools/opencv.svg" alt="OpenCV" height="22"> <img src="assets/tools/onnx.svg" alt="ONNX Runtime" height="22"> <img src="assets/tools/openvino.svg" alt="OpenVINO" height="22"> |
| **Apps** | <img src="assets/tools/fastapi.svg" alt="FastAPI" height="22"> <img src="assets/tools/django.svg" alt="Django" height="22"> <img src="assets/tools/streamlit.svg" alt="Streamlit" height="22"> <img src="assets/tools/java.svg" alt="Java" height="22"> <img src="assets/tools/spring-boot.svg" alt="Spring Boot" height="22"> <img src="assets/tools/javascript.svg" alt="JavaScript" height="22"> <img src="assets/tools/threejs.svg" alt="Three.js" height="22"> <img src="assets/tools/postgresql.svg" alt="PostgreSQL" height="22"> |
| **Shipping** | <img src="assets/tools/docker.svg" alt="Docker" height="22"> <img src="assets/tools/kubernetes.svg" alt="Kubernetes" height="22"> <img src="assets/tools/aws.svg" alt="AWS" height="22"> <img src="assets/tools/github-actions.svg" alt="GitHub Actions" height="22"> |
| **Healthcare** | DICOM · FDI tooth numbering · ICD-10 · HL7/ASTM basics |

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

### Let's talk

Tell me which demo you tried and what broke, or ask how any of it works.

- 💬 [Message me on LinkedIn](https://linkedin.com/in/wasay-syed/), the quickest way to reach me
- ✉️ [Ask how something works](mailto:sawasay135@gmail.com?subject=A%20question%20about%20one%20of%20your%20projects)
- 🤝 [Talk about working together](mailto:sawasay135@gmail.com?subject=Working%20together)
