<div align="center">

<a href="https://renilimmanuel.netlify.app/"><img src="https://renilimmanuel.netlify.app/social-preview.jpg" width="100%" alt="Renil Immanuel C, applied AI and machine learning engineer. Three IEEE papers, four projects and first place in a hackathon of 120+."></a>

<img src="https://readme-typing-svg.demolab.com/?font=Space+Grotesk&weight=600&size=26&duration=2600&pause=1100&color=7D9CFF&center=true&vCenter=true&width=720&height=46&lines=Answers+that+cite+the+exact+page;Failures+traced+to+where+they+began;Forecasts+from+low-cost+sensors;Open+to+AI+engineer+roles" alt="Open to AI engineer roles">

[![Portfolio](https://img.shields.io/badge/Portfolio-2B5CFF?style=for-the-badge)](https://renilimmanuel.netlify.app/)
[![Résumé](https://img.shields.io/badge/R%C3%A9sum%C3%A9-1C2B63?style=for-the-badge)](https://renilimmanuel.netlify.app/Renil_Immanuel_C_Resume.pdf)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-1C2B63?style=for-the-badge)](https://www.linkedin.com/in/renil-immanuel-b50027264/)
[![Email](https://img.shields.io/badge/Email-1C2B63?style=for-the-badge&logo=gmail&logoColor=white)](https://mail.google.com/mail/?view=cm&fs=1&to=crenilimmanuel@gmail.com)

</div>

I build retrieval systems, forecasting models and the software that makes them dependable. I’m a computer science graduate in Chennai, India, with three IEEE conference papers.

> [!TIP]
> **Hiring?** Two of my AI systems are running right now. Try [**VoiceRAG**](https://voice-rag-ai.streamlit.app/) or [**CloudRCA**](https://cloudrca.streamlit.app/) in your browser, with nothing to install.

## Running now

<table>
<tr>
<td width="50%" valign="top">

<a href="https://voice-rag-ai.streamlit.app/"><img src="https://renilimmanuel.netlify.app/img/voicerag.webp" width="100%" alt="VoiceRAG answering a question about a PDF with numbered page citations"></a>

### VoiceRAG
Ask a PDF by text or voice and get the exact page.

**43 of 44** questions found the right page<br>
**22 of 22** unanswerable questions refused, not guessed

[**Live demo**](https://voice-rag-ai.streamlit.app/) · [Code](https://github.com/Renil-Immanuel-C/VoiceRAG) · [Case study](https://renilimmanuel.netlify.app/#case-voicerag)

</td>
<td width="50%" valign="top">

<a href="https://cloudrca.streamlit.app/"><img src="https://renilimmanuel.netlify.app/img/cloudrca.webp" width="100%" alt="CloudRCA ranking the database as the root cause, with its evidence"></a>

### CloudRCA
Find which service really caused the failure.

**14 of 15** fault scenarios ranked right on every seed<br>
**900** seeded runs in the evaluation

[**Live demo**](https://cloudrca.streamlit.app/) · [Code](https://github.com/Renil-Immanuel-C/CloudRCA) · [Case study](https://renilimmanuel.netlify.app/#case-cloudrca)

</td>
</tr>
</table>

## Inside the systems

**VoiceRAG** checks for evidence before it calls the language model. If there is none, it says so.

```mermaid
flowchart LR
  P["PDF"] --> C["Page-aware<br/>chunks"]
  C --> V["Vector search<br/>bge-m3"]
  C --> K["Keyword search<br/>BM25"]
  Q["Typed or<br/>spoken question"] --> V
  Q --> K
  V --> F["Rank fusion"]
  K --> F
  F --> E{"Enough<br/>evidence?"}
  E -->|Yes| A["Answer with<br/>page citations"]
  E -->|No| N["Not in the<br/>documents"]
  classDef base fill:#0b1130,stroke:#5d7bff,color:#ffffff
  classDef good fill:#2b5cff,stroke:#9db4ff,color:#ffffff
  classDef stop fill:#7a2f1a,stroke:#ff7a4d,color:#ffffff
  class P,C,V,K,Q,F,E base
  class A good
  class N stop
```

**CloudRCA** separates the service that broke from the services that were only waiting on it.

```mermaid
flowchart LR
  T["Logs, metrics<br/>and traces"] --> D["Anomaly<br/>detection"]
  T --> G["Dependency<br/>graph"]
  D --> R["Own-fault<br/>evidence"]
  G --> R
  R --> O["Ranked<br/>root cause"]
  classDef base fill:#0b1130,stroke:#5d7bff,color:#ffffff
  classDef hot fill:#7a2f1a,stroke:#ff7a4d,color:#ffffff
  class T,D,G,R base
  class O hot
```

<details>
<summary><b>How I tested them, and what the numbers don’t show</b></summary>
<br>

- **VoiceRAG:** 66 questions on two documents. Adding keyword search took the right page from 36 to 43 of 44. The questions came from the project itself and an AI model graded the answers, so this is a development check, not an independent benchmark.
- **CloudRCA:** 900 seeded runs on simulated incidents, with confidence intervals. It has not been tested on real production outages.

</details>

## More work

| Project | What it does | Result |
|:--|:--|:--|
| [**Water Quality Monitoring**](https://renilimmanuel.netlify.app/#case-aquaculture) | Forecasts fish-pond conditions and controls aeration, with SMS alerts when the internet drops | 0.09 RMSE for dissolved oxygen, without a probe |
| [**FlakyGuard**](https://renilimmanuel.netlify.app/#case-flakyguard)<br>In development | Ranks unstable automated tests, so developers know what to fix first | 45,000 test results analysed in 0.4 s |

## Research

| Paper | Venue | Role |
|:--|:--|:--|
| [Automated Water Quality Monitoring and Prediction System Using AI and PINNs for Sustainable Aquaculture](https://doi.org/10.1109/IConSCEPT66142.2025.11436713) | IEEE IConSCEPT 2025 | First author |
| [Smart Pen with Contextual Intelligence: Revolutionizing Handwriting Recognition and Form Automation](https://doi.org/10.1109/ICCDS64403.2025.11209534) | IEEE ICCDS 2025 | First author |
| [A Self-Attention Framework for Abstractive Summarization of Meeting Conversations](https://doi.org/10.1109/ICCDS64403.2025.11209287) | IEEE ICCDS 2025 | Co-author |

## Tools I’ve built with

**LLM and retrieval**<br>
![RAG](https://img.shields.io/badge/RAG-1C2B63?style=flat-square) ![Groq](https://img.shields.io/badge/Groq-1C2B63?style=flat-square) ![Ollama](https://img.shields.io/badge/Ollama-1C2B63?style=flat-square&logo=ollama&logoColor=9DB4FF) ![ChromaDB](https://img.shields.io/badge/ChromaDB-1C2B63?style=flat-square) ![BM25](https://img.shields.io/badge/BM25-1C2B63?style=flat-square) ![Whisper](https://img.shields.io/badge/Whisper-1C2B63?style=flat-square)

**Machine learning**<br>
![scikit-learn](https://img.shields.io/badge/scikit--learn-1C2B63?style=flat-square&logo=scikitlearn&logoColor=9DB4FF) ![XGBoost](https://img.shields.io/badge/XGBoost-1C2B63?style=flat-square) ![LSTM](https://img.shields.io/badge/LSTM-1C2B63?style=flat-square) ![PINNs](https://img.shields.io/badge/PINNs-1C2B63?style=flat-square) ![NumPy](https://img.shields.io/badge/NumPy-1C2B63?style=flat-square&logo=numpy&logoColor=9DB4FF) ![Pandas](https://img.shields.io/badge/Pandas-1C2B63?style=flat-square&logo=pandas&logoColor=9DB4FF)

**Software and hardware**<br>
![Python](https://img.shields.io/badge/Python-1C2B63?style=flat-square&logo=python&logoColor=9DB4FF) ![TypeScript](https://img.shields.io/badge/TypeScript-1C2B63?style=flat-square&logo=typescript&logoColor=9DB4FF) ![Streamlit](https://img.shields.io/badge/Streamlit-1C2B63?style=flat-square&logo=streamlit&logoColor=9DB4FF) ![Pydantic](https://img.shields.io/badge/Pydantic-1C2B63?style=flat-square&logo=pydantic&logoColor=9DB4FF) ![pytest](https://img.shields.io/badge/pytest-1C2B63?style=flat-square&logo=pytest&logoColor=9DB4FF) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-1C2B63?style=flat-square&logo=githubactions&logoColor=9DB4FF) ![Arduino](https://img.shields.io/badge/Arduino-1C2B63?style=flat-square&logo=arduino&logoColor=9DB4FF) ![ESP8266](https://img.shields.io/badge/ESP8266-1C2B63?style=flat-square&logo=espressif&logoColor=9DB4FF)

---

<div align="center">

**1st place** among 120+ at the Sprint Hackathon, 2024 · **Elected Secretary** by 550+ student voters, 2023–24

**Building something with AI? [Email me](https://mail.google.com/mail/?view=cm&fs=1&to=crenilimmanuel@gmail.com).**

</div>
