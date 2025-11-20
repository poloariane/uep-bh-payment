npm install -g firebase-tools

firebase login

firebase init

npm install firebase

// Import the functions you need from the SDKs you need
import { initializeApp } from "firebase/app";
import { getAnalytics } from "firebase/analytics";
// TODO: Add SDKs for Firebase products that you want to use
// https://firebase.google.com/docs/web/setup#available-libraries

// Your web app's Firebase configuration
// For Firebase JS SDK v7.20.0 and later, measurementId is optional
const firebaseConfig = {
  apiKey: "AIzaSyAE2ung1p-oz8gVTqTHzDjLNZ8XYiy6lMI",
  authDomain: "uepbhpayment.firebaseapp.com",
  databaseURL: "https://uepbhpayment-default-rtdb.firebaseio.com",
  projectId: "uepbhpayment",
  storageBucket: "uepbhpayment.firebasestorage.app",
  messagingSenderId: "252248103056",
  appId: "1:252248103056:web:8de8c4b09b5ccbe7316015",
  measurementId: "G-26ELP16K94"
};

// Initialize Firebase
const app = initializeApp(firebaseConfig);
const analytics = getAnalytics(app);

firebase deploy