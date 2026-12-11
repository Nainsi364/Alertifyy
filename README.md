# Alertify – Fire & Smoke Detection

An AI-powered fire and smoke detection system developed using Python, YOLOv8, and OpenCV. Alertify detects potential fire and smoke incidents from video feeds and supports automated email notifications.

## Developer

**Nainsi Raj**  
B.Tech – Computer Science & Engineering (Artificial Intelligence)  
Galgotias College of Engineering and Technology

- GitHub: https://github.com/Nainsi364
- LinkedIn: https://www.linkedin.com/in/nainsi-raj-a5b118300

## Features

- Real-time fire and smoke detection
- YOLOv8-based object detection
- Webcam and CCTV feed monitoring
- Automatic detection screenshots
- Email notifications
- Confidence threshold filtering
- Annotated detection output
- Alert cooldown mechanism

## Technology Stack

- Python
- YOLOv8
- OpenCV
- Ultralytics
- PyTorch
- NumPy
- SMTP
- Python-dotenv

## Project Structure

```text
Alertify-FireSmokeDetection/
├── assets/
├── models/
├── alert.py
├── detect.py
├── main.py
├── requirements.txt
├── .env.example
├── .gitignore
├── LICENSE
└── README.md
```

## Installation

1. Clone the repository:

```bash
git clone https://github.com/Nainsi364/Alertify-FireSmokeDetection.git
```

2. Navigate into the project:

```bash
cd Alertify-FireSmokeDetection
```

3. Create a virtual environment:

```bash
python -m venv venv
```

4. Activate it:

```bash
venv\Scripts\activate
```

5. Install dependencies:

```bash
pip install -r requirements.txt
```

## Environment Configuration

Create a `.env` file using `.env.example` as a reference.

```env
GMAIL_ADDRESS=yourgmail@gmail.com
GMAIL_APP_PASSWORD=your_app_password
ALERT_TO_EMAIL=recipient1@gmail.com,recipient2@gmail.com
```

Use a Gmail App Password. Never upload actual credentials to GitHub.

## Run the Project

```bash
python main.py
```

## Future Scope

- Telegram and WhatsApp notifications
- Cloud deployment
- Multi-camera support
- Industrial IoT integration
- Edge AI deployment
- Mobile application support

---

**Developed and maintained by Nainsi Raj.**