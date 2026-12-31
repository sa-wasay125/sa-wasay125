<p align="center">
  <img src="assets/profile-banner.svg" alt="Abdul Wasay Syed, AI/ML Engineer" width="100%">
</p>

<p align="center">
  <a href="https://citewise-rag.streamlit.app"><img src="assets/btn-citewise.svg" alt="Try Citewise" height="38"></a>
  <a href="https://emotion-echo-ten.vercel.app"><img src="assets/btn-emotionecho.svg" alt="Try EmotionEcho" height="38"></a>
  <a href="https://linkedin.com/in/wasay-syed/"><img src="assets/btn-linkedin.svg" alt="LinkedIn" height="38"></a>
  <a href="mailto:sawasay135@gmail.com"><img src="assets/btn-email.svg" alt="Email" height="38"></a>
</p>

I build AI products end to end: the model, the API, the interface and the deployment. AI/ML Engineer at Smart Softech Services, Hyderabad. B.E. in Computer Science (AI & ML), Lords Institute of Engineering and Technology, class of 2026.

## Live projects

<table>
<tr>
<td width="50%" valign="top">

<a href="https://citewise-rag.streamlit.app"><img src="assets/citewise.jpg" alt="Citewise: ask your documents, check every answer" width="100%"></a>

### Citewise

**Multi-document RAG: ask questions across all your PDFs and check every answer.** Each fact is cited by document and page, and the citation is checked against the text. If the documents don't say, it refuses instead of guessing.

- 20 of 20 answers correct in its own fact-check suite, median reply 0.9 s
- Searches each document separately, so long ones don't drown out short ones
- 52 automated tests, Docker ready

`FastAPI` `FAISS` `BGE embeddings` `Groq` `Streamlit`

**[▶ Open the app](https://citewise-rag.streamlit.app)** &nbsp;·&nbsp; [Code](https://github.com/sa-wasay125/citewise-rag)

</td>
<td width="50%" valign="top">

<a href="https://emotion-echo-ten.vercel.app"><img src="assets/emotionecho.jpg" alt="EmotionEcho: someone to talk to who notices" width="100%"></a>

### EmotionEcho

**A companion that notices how you look and sound, not just what you type.** Talk to it like a video call, and it adapts as your mood changes.

- Mood is read in your browser, so camera video never leaves your device
- Vision Transformer and audio CNN, trained in PyTorch and exported to ONNX
- No face in view means no guess

`PyTorch` `ONNX Runtime Web` `FastAPI` `Gemini` `JavaScript`

**[▶ Open the app](https://emotion-echo-ten.vercel.app)** &nbsp;·&nbsp; [Code](https://github.com/sa-wasay125/emotion-echo)

</td>
</tr>
</table>

## At work

<table>
<tr>
<td width="42%" valign="top">
<a href="https://sa-wasay125.github.io/wic-download/"><img src="assets/wic.jpg" alt="WIC, the wireless intraoral camera app" width="100%"></a>
</td>
<td valign="top">

### WIC

**A dental camera app with AI that works offline.** Built at Smart Softech Services.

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
<a href="https://github.com/sa-wasay125/roadwarden"><img src="assets/roadwarden.gif" alt="RoadWarden confirming triple riding and a red-light jump in its traffic simulator" width="100%"></a>
</td>
<td valign="top">

### RoadWarden

**Traffic-violation detection that would rather stay silent than be wrong.** It checks six violations on an ordinary CPU, and a person reviews every case.

- Finds 93% of motorcycles on held-out photos of Indian traffic
- Confirms a violation with a statistical test across frames, not a single picture
- Blurred evidence clips in a tamper-evident ledger

`ONNX Runtime` `OpenVINO` `PyTorch` `FastAPI` `Docker` &nbsp;·&nbsp; [Code](https://github.com/sa-wasay125/roadwarden)

</td>
</tr>
</table>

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

## Building now

- Dental imaging AI and a private LLM assistant for dentists at Smart Softech Services

## Tools I use

| | |
|---|---|
| **AI** | PyTorch · TensorFlow · Hugging Face · LangChain · LangGraph · FAISS · Gemini · OpenAI |
| **Vision** | RF-DETR · OpenCV · YOLO · ONNX · OpenVINO |
| **Apps** | Python · SQL · FastAPI · Django · Streamlit |
| **Healthcare** | DICOM · FDI tooth numbering · ICD-10 · HL7/ASTM basics |
| **Shipping** | Docker · Kubernetes · AWS · CI/CD |

<p align="center"><sub>The quickest way to reach me is <a href="https://linkedin.com/in/wasay-syed/">LinkedIn</a>.</sub></p>
