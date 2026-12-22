<div align="center">

<img src="./assets/banner.svg" alt="Zarifi Mohamed Abdelhadi — Full Stack Developer · AI Engineer · Systems Designer" width="100%">

<img src="./assets/typing.svg" alt="Full Stack Developer · AI Engineer · Systems Designer" width="560">

![Status](https://img.shields.io/badge/Status-Looking%20for%20a%20PFE%20Opportunity-10B981?style=for-the-badge)
![Location](https://img.shields.io/badge/Location-Boumerd%C3%A8s%2C%20Algeria-D97706?style=for-the-badge)
![Education](https://img.shields.io/badge/5th--Year%20State%20Engineer-Computer%20Science%20%7C%20Software%20Engineering-059669?style=for-the-badge)

</div>

> I build distributed systems, intelligent platforms, and reliable software — from production ML pipelines and microservices to real-time graphics engines and embedded IoT prototypes. My work sits at the intersection of **software engineering, AI, networks, and systems design**.

---

## 🧑‍💻 About

- 🎓 **5th-year State Engineer, Computer Science (Software Engineering)** — University M'Hamed Bougara, Boumerdès, Algeria *(2022–2027)*
- 🔭 Currently looking for a **Final Year Project (PFE) opportunity**
- 💼 Experience in network infrastructure, IT security, and satellite communications
- 🌍 Arabic *(native)* · English *(professional, ~90%)* · French *(working proficiency, ~60%)*

### ⌨️ Same Engineer, Three Dialects

One profile, expressed as data, as a schema, and as a type system:

<details>
<summary><b>🗂️ <code>profile.json</code></b> — the data</summary>

```json
{
  "developer": "Zarifi Mohamed Abdelhadi",
  "title": "Full Stack Developer & AI Engineer — Systems Designer",
  "location": "Boumerdès, Algeria",
  "education": {
    "degree": "5th-year State Engineer, Computer Science (Software Engineering)",
    "university": "University M'Hamed Bougara, Boumerdès",
    "period": "2022–2027"
  },
  "status": "seeking_pfe_opportunity",
  "focus": ["distributed-systems", "ml-pipelines", "microservices", "graphics", "embedded-iot"],
  "languages": ["Arabic (native)", "English (~90%)", "French (~60%)"],
  "contact": {
    "github": "https://github.com/mz-ed",
    "linkedin": "https://www.linkedin.com/in/m-zarifi",
    "kaggle": "https://www.kaggle.com/mohamedzarifi",
    "email": "mohamedzarifi12@gmail.com"
  }
}
```

</details>

<details>
<summary><b>🛢️ <code>profile.sql</code></b> — the schema</summary>

```sql
CREATE TABLE engineer (
    id         SERIAL PRIMARY KEY,
    name       TEXT NOT NULL DEFAULT 'Zarifi Mohamed Abdelhadi',
    title      TEXT NOT NULL DEFAULT 'Full Stack Developer & AI Engineer — Systems Designer',
    location   TEXT NOT NULL DEFAULT 'Boumerdès, Algeria',
    status     TEXT NOT NULL DEFAULT 'seeking_pfe_opportunity',
    focus      TEXT[] NOT NULL DEFAULT ARRAY['distributed systems','ML pipelines','microservices','embedded/IoT']
);

INSERT INTO engineer (name, title, location, status)
VALUES ('Zarifi Mohamed Abdelhadi',
        'Full Stack Developer & AI Engineer — Systems Designer',
        'Boumerdès, Algeria',
        'seeking_pfe_opportunity');

SELECT name, title, focus FROM engineer;
-- Zarifi Mohamed Abdelhadi | Full Stack Developer & AI Engineer — Systems Designer | {distributed systems,ML pipelines,microservices,embedded/IoT}
```

</details>

<details>
<summary><b>🦀 <code>profile.rs</code></b> — the type system</summary>

```rust
enum Status { SeekingPfe, Building, Shipping }

struct Profile {
    name: &'static str,
    title: &'static str,
    focus: Vec<&'static str>,
    status: Status,
}

impl Profile {
    fn new() -> Self {
        Self {
            name: "Zarifi Mohamed Abdelhadi",
            title: "Full Stack Developer & AI Engineer — Systems Designer",
            focus: vec!["distributed systems", "ML pipelines", "microservices", "graphics", "embedded/IoT"],
            status: Status::SeekingPfe,
        }
    }
    fn ship(&self) {
        println!("{} — {}\nfocus: {:?}", self.name, self.title, self.focus);
    }
}

fn main() {
    Profile::new().ship();
}
```

</details>

```bash
$ whoami
zarifi-mohamed-abdelhadi
$ ./profile --status
5th-year State Engineer · seeking a PFE opportunity · Boumerdès, Algeria
```

---

## 🛠️ Tech Stack

### Languages & Frameworks
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat&logo=kotlin&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat&logo=cplusplus&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat&logo=react&logoColor=black)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat&logo=nextdotjs&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat&logo=express&logoColor=white)
![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=flat&logo=nestjs&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=flat&logo=django&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat&logo=springboot&logoColor=white)

### AI / Machine Learning
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat&logo=tensorflow&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-D00000?style=flat&logo=keras&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat&logo=opencv&logoColor=white)
`Computer Vision` · `Deep Learning` · `NLP / BERT` · `RAG / LLMs` · `Pandas` · `NumPy`

### Cloud & DevOps
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat&logo=kubernetes&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat&logo=githubactions&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black)
`CI/CD` · `Vercel` · `Render` · `Railway` · `Netlify` · `Cloudflare`

### Databases & Systems
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat&logo=mongodb&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat&logo=redis&logoColor=white)
![Neo4j](https://img.shields.io/badge/Neo4j-4581C3?style=flat&logo=neo4j&logoColor=white)
![Apache Kafka](https://img.shields.io/badge/Apache%20Kafka-231F20?style=flat&logo=apachekafka&logoColor=white)
`Cassandra` · `Prisma` · `Mongoose` · `TypeORM`

### Mobile, Embedded & IoT
![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-4285F4?style=flat&logo=jetpackcompose&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino-00979D?style=flat&logo=arduino&logoColor=white)
`Proteus` · `Sensors` · `Embedded C/C++` · `Maven` · `Gradle`

### Tools
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)
![Figma](https://img.shields.io/badge/Figma-F24E1E?style=flat&logo=figma&logoColor=white)
![Jira](https://img.shields.io/badge/Jira-0052CC?style=flat&logo=jira&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=flat&logo=postman&logoColor=white)
`Agile / Scrum`

---

### 🏗️ How My Systems Fit Together

```mermaid
flowchart LR
    subgraph Client["Clients"]
        WEB["Next.js / React"]
        MOB["Kotlin · Jetpack Compose"]
    end
    subgraph API["API Layer"]
        A1["FastAPI"]
        A2["NestJS · Django · Spring Boot"]
    end
    subgraph Async["Async Backbone"]
        Q["Redis Queue · Kafka"]
    end
    subgraph Compute["Compute"]
        W["Celery Workers"]
        SB["Isolated Sandbox"]
        ML["ML / CV Pipelines"]
    end
    subgraph Data["Data"]
        PG[("PostgreSQL")]
        MG[("MongoDB · Redis")]
    end
    WEB --> A1 & A2
    MOB --> A2
    A1 & A2 --> Q --> W
    W --> SB & ML
    A1 & A2 --> PG & MG
    W --> PG & MG
    classDef api fill:#06281e,stroke:#10b981,color:#eafff5;
    classDef data fill:#241108,stroke:#d97706,color:#fff3e6;
    class A1,A2 api;
    class PG,MG data;
```

---

## ⭐ Featured Projects

| Project | Description | Stack |
| :--- | :--- | :--- |
| [**Code Evaluation Platform**](https://github.com/code-eval-org) — *Team Lead* | Distributed code-evaluation platform with FastAPI API, Celery workers, Redis queueing, PostgreSQL, and isolated sandbox execution *(4 repos: platform, infra, problems, Next.js frontend)* | FastAPI · Celery · Redis · PostgreSQL · Next.js |
| [**Smart AI Platform for Hospitals**](https://github.com/pld-organization) | Production ML pipeline for clinical diagnostic metrics and prognostics | FastAPI · Kotlin · Microservices · Docker · Redis · MongoDB |
| [**R3DO**](https://github.com/mz-ed/R3DO) | Real-time CPU ray tracer / editor: 10×10×10 voxel DDA, sculpting, heightmap terrain, skeletons, animation clips, multiple render modes | C++ · X11 |
| [**Internship Finder & Manager — Medical Portals**](https://github.com/medical-interships) | Microservices platform for medical internship portals | NestJS · React · MySQL |
| [**Drug Stocking & Logistics Ecosystem**](https://github.com/MedSupply-Manager) | B2B ecosystem for medical supply stocking and logistics | Node.js · MongoDB · Kafka |
| [**Hospital ERP & Warehouse Automation**](https://github.com/mz-ed/hospital_managment-system) | Hospital ERP with warehouse automation | Django · PostgreSQL |

**Embedded / IoT prototypes**

- 🚗 **Intelligent Parking System** — Arduino UNO, HC-SR04, IR entry/exit counting, SG90 servo barrier, LCD via I2C/PCF8574, Proteus simulation
- 🛡️ **Gas Detection & Safety Alert System** — Banded safe / warning / danger alerts, tested at no / medium / high gas levels

---

## 🤖 AI Research

Selected work on [Kaggle](https://www.kaggle.com/mohamedzarifi):

- 🫁 **Lung cancer classification** — hybrid model · **97% accuracy**
- 🔬 **Lung cancer cells classification** — **100% accuracy** *(adapted from Sadoune Fadjeir)*
- 🧠 **Hybrid Model NN + QNN**
- 🎯 **LIDC-IDRI lung nodules segmentation** — Dice **0.827**
- 🎯 **Breast cancer CT segmentation** — Dice **0.81**
- 🏥 **Global multi-medical media classifier**
- 💬 **Sentiment analysis — 1.4M challenge** *(BiLSTM)* · **Sentiment analyser using BERT**
- 📚 **Crime and Punishment RAG system**
- 🛰️ **Satellite anomaly detection** · **Data generator**

---

## 💼 Experience

### Software Engineering Intern — Aéroport Houari Boumediene
**Network & IT Security · Algiers · 2025–2026**
- Audited airport-wide critical network paths and security design topologies
- Maintained zero-downtime infrastructure configurations
- Evaluated threat vectors and network isolation

### Network Intern — Algérie Télécom Satellite
**Lakhdaria · Jun–Sep 2025**
- Monitored and maintained satellite communication architectures
- Configured and troubleshot enterprise network hardware

---

## 🌐 Portfolio

> Multi-page portfolio — **Intro / Software / AI / Graphics / Embedded**
>
> [**github.com/mz-ed/zarifi-mohamed-abdelhadi**](https://github.com/mz-ed/zarifi-mohamed-abdelhadi)

---

<div align="center">

## 📊 GitHub at a Glance

<div align="center">
<img src="https://github-readme-stats.vercel.app/api?username=mz-ed&amp;show_icons=true&amp;hide_border=true&amp;bg_color=0d1117&amp;title_color=10B981&amp;icon_color=D97706&amp;text_color=c9d1d9" alt="mz-ed GitHub stats" width="480">
</div>

<div align="center"><img src="./assets/divider.svg" alt="" width="90%"></div>

## 📬 Contact

[![GitHub](https://img.shields.io/badge/GitHub-mz--ed-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/mz-ed)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Mohamed%20Zarifi-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/m-zarifi)
[![Kaggle](https://img.shields.io/badge/Kaggle-mohamedzarifi-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white)](https://www.kaggle.com/mohamedzarifi)
[![Email](https://img.shields.io/badge/Email-mohamedzarifi12%40gmail.com-10B981?style=for-the-badge&logo=gmail&logoColor=white)](mailto:mohamedzarifi12@gmail.com)

*Open to a Final Year Project (PFE) opportunity.*

</div>
