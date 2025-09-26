# Cricketers Face Recognition Using AWS Services

A  Cricketers Face Recognition Usig AWS Services, serverless face recognition system built with **Flask** and deployed on **AWS** services including **Lambda, S3, and DynamoDB**. The project demonstrates scalable architecture, secure cloud practices, and real-time face matching.

---

## 🚀 Features

* Flask-based web interface for image upload and recognition
* Serverless architecture with **AWS Lambda**
* Image storage and retrieval using **Amazon S3**
* Metadata management with **DynamoDB**
* Secure access control with **IAM roles and policies**
* Automated image ingestion with Python scripts

---

## 🛠️ Tech Stack

* **Frontend:** Flask, HTML, Jinja2 Templates
* **Backend:** Python (boto3 for AWS integration)
* **Cloud Services:** AWS Lambda, Amazon S3, DynamoDB, IAM
* **Other Tools:** Pillow (image processing), JSON

---

## 📂 Project Structure

```
├── app.py                # Flask application
├── lambdafunction.py     # AWS Lambda handler
├── putimages.py          # Script to upload images to S3/DynamoDB
├── policy.json           # IAM policy configuration
├── templates/            # HTML templates for UI
├── requirements.txt      # Dependencies
├── images/               # Sample face images
```

---

## ⚙️ Setup Instructions

### 1. Clone the repository

```bash
git clone https://github.com/your-username/aws-face-recognition.git
cd aws-face-recognition
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Configure AWS

* Create **S3 bucket** for image storage
* Create **DynamoDB table** for metadata (e.g., `cricketers_collection`)
* Setup **IAM user/roles** with policies from `policy.json`

### 4. Run the Flask app locally

```bash
python app.py
```

Access the app at `http://127.0.0.1:5000/`

### 5. Deploy Lambda function

* Zip `lambdafunction.py` and dependencies
* Deploy on **AWS Lambda** and connect with S3 triggers

---

## 📊 Demo Workflow

1. Upload an image through the Flask web interface
2. Image gets stored in **Amazon S3**
3. Metadata recorded in **DynamoDB**
4. AWS Lambda processes image and performs recognition logic

---

## 🔒 Security

* **IAM policies** enforce least-privilege access
* **AWS managed services** ensure high availability and scalability

---

## 🌟 Future Enhancements

* Integrate AWS Rekognition for more advanced face recognition
* Add user authentication with AWS Cognito
* Deploy Flask app on AWS Elastic Beanstalk or EC2 for production

---

## 📜 License

This project is licensed under the MIT License.
