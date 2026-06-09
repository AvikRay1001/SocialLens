<div align="center">
  <img src="frontend/public/logo.jpeg" alt="SocialLens Logo" width="250">

  # SocialLens

  [![Next.js](https://img.shields.io/badge/Next.js-15-black?style=for-the-badge&logo=next.js)](https://nextjs.org/)
  [![AWS](https://img.shields.io/badge/AWS-Serverless-232F3E?style=for-the-badge&logo=amazon-aws)](https://aws.amazon.com/)
  [![Amazon Bedrock](https://img.shields.io/badge/Amazon_Bedrock-NovaPro-FF9900?style=for-the-badge&logo=amazon-aws)](https://aws.amazon.com/bedrock/)
  [![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-v4-38B2AC?style=for-the-badge&logo=tailwind-css)](https://tailwindcss.com/)
  [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](https://opensource.org/licenses/MIT)

  **A highly scalable, cloud-native multimodal AI platform engineered to decode and optimize content for the diverse Indian demographic.**
</div>

---

## 🚀 OVERVIEW & IMPACT

**SocialLens** is a next-generation analytical engine built for content creators, tearing down short-form videos (Reels, Shorts) into their visual, audio, and cultural DNA. By leveraging a highly parallelized multimodal AI pipeline, it delivers instantaneous, actionable insights to maximize audience retention and engagement.

Engineered for massive scale and relentless performance, SocialLens utilizes an event-driven serverless architecture built heavily on AWS. We've optimized the async SQS worker pipelines and Lambda executions to drastically reduce video processing bottlenecks, achieving **near-instantaneous DNA synthesis and sub-second generational heatmaps**—all while dynamically managing state through a robust DynamoDB layer.

---

## 💻 TECH STACK

### 🎨 Frontend
- **Framework:** Next.js 16 (React 19)
- **Styling & UI:** Tailwind CSS v4, Framer Motion, `clsx`, `tailwind-merge`
- **Data Visualization:** Recharts
- **Integration:** AWS Amplify for seamless Cognito auth

### ⚙️ Backend & AI
- **Compute:** AWS Lambda (Node.js/Python workers)
- **Messaging Pipeline:** Amazon SQS (High-throughput async processing queues)
- **Generative AI:** Amazon Bedrock (NovaPro), Gemini 2.5 Flash Lite
- **Computer Vision & Audio:** AWS Rekognition, AWS Transcribe

### ☁️ Cloud / Infrastructure
- **Hosting:** Amazon EC2 & Route 53 (`sociallensapp.com`)
- **Authentication:** Amazon Cognito
- **Database & Storage:** Amazon DynamoDB, Amazon S3 (with Presigned URLs)

---

## ✨ CORE FEATURES

- 🧬 **Multimodal DNA Synthesis:** Highly parallelized architecture concurrently processes video frames (Rekognition) and audio (Transcribe) directly into Amazon Bedrock for rapid synthesis.
- 🤖 **Multi-Agent Societal Simulation:** Advanced prompt engineering simulates distinct generational cohorts (GenZ, Millennials, Boomers) in a zero-latency feedback loop before a post goes live.
- 🗣️ **Native Hinglish Parsing:** Custom NLP pipelines specifically tuned for Indian code-switching and Romanized Hindi text, ensuring zero context loss.
- ⚡ **Event-Driven Resilience:** SQS-backed async worker pipelines guarantee fault-tolerant content scraping (Instagram/YouTube) and analysis under massive load spikes.
- 📊 **Retention Risk Heatmaps:** Frame-by-frame visual drop-off predictions engineered to eliminate sluggish pacing and bad transitions.

---

## 🧠 ARCHITECTURE

![Social Lens Architecture Diagram](./SocialLens_architecture.png)

**System Design Flow:**
1. **Client Interaction:** Next.js handles the presentation layer on EC2. Users upload or link content, strictly authenticated via Cognito.
2. **Ingestion & Queueing:** Heavy lifting (video downloading via Scrape API or YouTube analysis) is immediately pushed to Amazon SQS (`ContentProcessingQueue`), instantly freeing up the client.
3. **Parallel AI Processing:** Serverless AWS Lambdas pull from the queue, fanning out tasks synchronously to AWS Rekognition, Transcribe, and Gemini.
4. **Synthesis & Storage:** Processed modalities converge into Amazon Bedrock to extract societal DNA. Results are instantly hydrated into DynamoDB, while the client actively polls or receives WebSockets for the finalized analysis.

---

## 🛠️ GETTING STARTED

### Prerequisites
- Node.js (v18+)
- AWS IAM Credentials (with access to `ap-south-1` resources like Bedrock, SQS, DynamoDB, S3)

### Environment Variables

Create a `.env.local` file in the `frontend` directory based on this mock configuration:

| Variable | Description | Example / Placeholder |
| :--- | :--- | :--- |
| `NEXT_PUBLIC_SL_USER_POOL_ID` | Cognito User Pool ID | `ap-south-1_xxxxxxxxx` |
| `NEXT_PUBLIC_SL_CLIENT_ID` | Cognito Client App ID | `123abc456def789ghi` |
| `SL_ACCESS_KEY_ID` | AWS IAM Access Key | `AKIAIOSFODNN7EXAMPLE` |
| `SL_SECRET_ACCESS_KEY` | AWS IAM Secret Key | `wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY` |
| `SL_SQS_QUEUE_URL` | Main Processing Queue | `https://sqs.ap-south-1.amazonaws.com/...` |

### Installation

**1. Clone the repository**
```bash
git clone https://github.com/IrfanHussain25/SocialLens.git
cd SocialLens/frontend
```

**2. Install Dependencies**
```bash
npm install
```

**3. Run the Development Server**
```bash
npm run dev
```

The application will be running locally at `http://localhost:3000`.

---

## 📡 API REFERENCE

While much of the backend operates via Serverless SQS, the application exposes key Next.js API routes that interface with AWS:

| Method | Endpoint | Description | Auth Required |
| :--- | :--- | :--- | :---: |
| `POST` | `/api/analyze/youtube` | Dispatches a YouTube video URL to the SQS worker for multimodal analysis | ✅ |
| `POST` | `/api/analyze/instagram` | Dispatches an IG Reel URL to the scraping worker and initiates DNA synthesis | ✅ |
| `GET` | `/api/results/:id` | Polls DynamoDB for the completed Bedrock analysis and societal heatmaps | ✅ |
| `POST` | `/api/upload/presign` | Generates a secure S3 presigned URL for direct client-to-storage video uploads | ✅ |

---

## 🤝 CONTRIBUTING & LICENSE

We welcome contributions to make SocialLens even better! 

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

This project is licensed under the MIT License. See the `LICENSE` file for more details.
