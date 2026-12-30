<div align="center">

# <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Hand%20gestures/Waving%20Hand.png" width="38" alt=""> Renil Immanuel C

<img src="https://readme-typing-svg.demolab.com/?font=Space+Grotesk&weight=600&size=24&duration=2600&pause=1100&color=7D9CFF&center=true&vCenter=true&width=640&height=40&lines=Applied+AI+and+machine+learning+engineer;Answers+that+cite+the+exact+page;Failures+traced+to+where+they+began;Open+to+AI+engineer+roles" alt="Applied AI and machine learning engineer">

[![Portfolio](https://img.shields.io/badge/Portfolio-2B5CFF?style=for-the-badge)](https://renilimmanuel.netlify.app/)
[![Résumé](https://img.shields.io/badge/R%C3%A9sum%C3%A9-0FAE9B?style=for-the-badge)](https://renilimmanuel.netlify.app/Renil_Immanuel_C_Resume.pdf)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/renil-immanuel-b50027264/)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](https://mail.google.com/mail/?view=cm&fs=1&to=crenilimmanuel@gmail.com)

I build AI systems that show their evidence. Computer science graduate, Chennai, India.

</div>

## <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Travel%20and%20places/Rocket.png" width="28" alt=""> Projects

<table>
<tr>
<td width="50%" valign="top">

### <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Objects/Studio%20Microphone.png" width="28" alt=""> VoiceRAG
Ask a PDF by text or voice and get the exact page.

**43 of 44** right pages found · **22 of 22** unanswerable refused

[**▶ Live demo**](https://voice-rag-ai.streamlit.app/) · [Code](https://github.com/Renil-Immanuel-C/VoiceRAG)

</td>
<td width="50%" valign="top">

### <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Objects/Satellite%20Antenna.png" width="28" alt=""> CloudRCA
Find which service really caused the failure.

**14 of 15** fault scenarios ranked right · **900** seeded runs

[**▶ Live demo**](https://cloudrca.streamlit.app/) · [Code](https://github.com/Renil-Immanuel-C/CloudRCA)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Travel%20and%20places/Water%20Wave.png" width="28" alt=""> Water Quality Monitoring
Forecast a fish pond’s health and switch on the aerators.

**0.09 RMSE** for dissolved oxygen, without a probe

[**Case study**](https://renilimmanuel.netlify.app/#case-aquaculture) · [IEEE paper](https://doi.org/10.1109/IConSCEPT66142.2025.11436713)

</td>
<td width="50%" valign="top">

### <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Objects/Test%20Tube.png" width="28" alt=""> FlakyGuard
Know which unstable test to fix first.

**45,000** test results analysed in **0.4 s**

[**Case study**](https://renilimmanuel.netlify.app/#case-flakyguard) · In development

</td>
</tr>
</table>

<details>
<summary><b>See how VoiceRAG and CloudRCA work, and how I tested them</b></summary>
<br>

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

- **VoiceRAG:** 66 questions on two documents. Adding keyword search took the right page from 36 to 43 of 44. The questions came from the project itself and an AI model graded the answers, so this is a development check, not an independent benchmark.
- **CloudRCA:** 900 seeded runs on simulated incidents, with confidence intervals. It has not been tested on real production outages.

</details>

## <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Objects/Microscope.png" width="28" alt=""> Research at IEEE

- [**AI and PINNs for aquaculture water quality**](https://doi.org/10.1109/IConSCEPT66142.2025.11436713) · First author, IConSCEPT 2025
- [**Smart pen handwriting recognition**](https://doi.org/10.1109/ICCDS64403.2025.11209534) · First author, ICCDS 2025
- [**Meeting summarisation with self-attention**](https://doi.org/10.1109/ICCDS64403.2025.11209287) · Co-author, ICCDS 2025

## <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Objects/Gem%20Stone.png" width="28" alt=""> Stack

**LLM and retrieval**<br>
![RAG](https://img.shields.io/badge/RAG-7C3AED?style=flat-square) ![Groq](https://img.shields.io/badge/Groq-F55036?style=flat-square) ![Ollama](https://img.shields.io/badge/Ollama-52606D?style=flat-square&logo=ollama&logoColor=white) ![ChromaDB](https://img.shields.io/badge/ChromaDB-E0457B?style=flat-square) ![BM25](https://img.shields.io/badge/BM25-B45309?style=flat-square) ![Whisper](https://img.shields.io/badge/Whisper-0E8C6D?style=flat-square)

**Machine learning**<br>
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white) ![XGBoost](https://img.shields.io/badge/XGBoost-1769AA?style=flat-square) ![LSTM](https://img.shields.io/badge/LSTM-C2185B?style=flat-square) ![PINNs](https://img.shields.io/badge/PINNs-00838F?style=flat-square) ![NumPy](https://img.shields.io/badge/NumPy-4D77CF?style=flat-square&logo=numpy&logoColor=white) ![Pandas](https://img.shields.io/badge/Pandas-E70488?style=flat-square&logo=pandas&logoColor=white)

**Software and hardware**<br>
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=FFD43B) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white) ![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=flat-square&logo=pydantic&logoColor=white) ![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) ![Arduino](https://img.shields.io/badge/Arduino-00878F?style=flat-square&logo=arduino&logoColor=white) ![ESP8266](https://img.shields.io/badge/ESP8266-E7352C?style=flat-square&logo=espressif&logoColor=white)

## <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Activities/Trophy.png" width="28" alt=""> Wins

**1st place** among 120+ at the Sprint Hackathon, 2024 · **Elected Secretary** by 550+ student voters, 2023–24
