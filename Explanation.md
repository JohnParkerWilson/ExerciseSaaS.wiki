Explanation - discuss in detail the code and how it works and how you deployed it to GAE

✅ Project Summary

This is a full-stack image analysis application built for the assignment: Tech Stack:

* Frontend: Vite + React + Tailwind CSS + Axios


* Backend: Node.js + Express + Google Vision API


* Deployment: Google App Engine (GAE)

How It Works：

1. Frontend (React)

UploadPage.tsx

* Lets users upload an image file.


* Shows a preview of the image.


* On “Analyze Image” button click, it sends the image to the backend:


<img width="1149" alt="Screenshot 2025-04-12 at 3 12 12 PM" src="https://github.com/user-attachments/assets/09a34441-02f3-4e44-a9f3-e5921696fb16" />


AnalyzeImage.tsx

* Receives label data (from Vision API) from backend.


* Displays results with label name and confidence % using animated progress bars.

2. Backend(Node.js+Express)

server.ts

* Sets up routes:

<img width="472" alt="Screenshot 2025-04-12 at 3 14 40 PM" src="https://github.com/user-attachments/assets/741dda30-f069-4f45-b7b7-a599acd17147" />

* Serves the built React frontend

routes/vision.ts

* Uses multer to handle image uploads.

* Calls Google Cloud Vision API:

* Responds with JSON: { labels: [...] }

How to Deploy to Google App Engine：


Step 1: Create app.yaml


<img width="834" alt="Screenshot 2025-04-12 at 4 23 24 PM" src="https://github.com/user-attachments/assets/e0b2f6fd-e1b2-4a45-93f1-d68086e03ced" />

Step 2: Build the React App into Backend Directory

Edit vite.config.ts to build into the backend folder:

Then run:


cd client


npm run build


Step 3: Deploy to GAE


cd server


gcloud app deploy


![Screenshot 2025-04-14 at 12 57 19 AM](https://github.com/user-attachments/assets/f9923795-d1ff-47f3-87fd-5987575f0e4a)

We will get a live URL like:

https://project2-454000.wl.r.appspot.com/



