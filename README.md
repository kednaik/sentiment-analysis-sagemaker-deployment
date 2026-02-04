# Deploying Sentiment Analysis on AWS SageMaker with Hugging Face

This project demonstrates how to deploy a state-of-the-art Sentiment Analysis model from the Hugging Face Hub to a persistent, real-time inference endpoint using Amazon SageMaker.

## 🚀 Overview
Amazon SageMaker is a fully managed service that allows for building, training, and deploying machine learning models quickly [cite: 1.1]. This project focuses on the **deployment phase**, utilizing SageMaker's managed endpoints to serve a RoBERTa-based model [cite: 1.2].

## 🛠️ Tech Stack
* **Cloud Platform:** AWS (Amazon SageMaker) [cite: 1.1]
* **Framework:** PyTorch & Transformers [cite: 2.1]
* **Model:** `cardiffnlp/twitter-roberta-base-sentiment-latest` [cite: 3.4]
* **Programming Language:** Python 3.12 [cite: Notebook Content]

## 📋 Key Features
* **Managed Infrastructure:** Uses SageMaker Deep Learning Containers (DLCs) pre-configured with PyTorch and Transformers [cite: 2.1].
* **Real-time Inference:** Creates a persistent HTTP URL (endpoint) for low-latency predictions [cite: 1.2, 3.5].
* **Scalable Hosting:** Hosted on `ml.m5.xlarge` instances with auto-scaling capabilities [cite: 3.1, 4.3].
* **Secure Access:** Utilizes AWS IAM execution roles for secure service-to-service communication [cite: 3.2].

## ⚙️ Installation & Setup
To maintain compatibility with the provided notebook, use the following version pinning:

```bash
pip install 'sagemaker<3.0.0'
pip install transformers
```

## 🚀 Usage

### 1. Initialize SageMaker Session
The script automatically fetches the execution role to authorize model deployment [cite: 3.1].

### 2. Configure Hugging Face Model
Define the Model ID and the specific task (text-classification) [cite: 3.3].

### 3. Deploy to Endpoint
The model is deployed to an `ml.m5.xlarge` instance [cite: 4.3].

```python
predictor = huggingface_model.deploy(
    initial_instance_count=1,
    instance_type='ml.m5.xlarge'
)
```

### 4. Run Inference
```python
result = predictor.predict({"inputs": "Your text here"})
```

## 💰 Cost Management
Remember to delete your endpoint after use to avoid hourly instance charges [cite: 3.4, 4.3]:
```python
predictor.delete_endpoint()
```

## 🔮 Future Enhancements
* **Serverless Inference:** Transition to pay-per-request billing for inconsistent traffic [cite: 1.4, 4.5].
* **Model Monitoring:** Implement SageMaker Model Monitor to detect performance decay [cite: 1.3].
* **A/B Testing:** Deploy multiple model versions to the same endpoint for comparative testing [cite: 1.2].
