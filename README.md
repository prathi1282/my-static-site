 🌐 Host a Static Website with GitHub Pages

## 📘 Project Overview
This project demonstrates how to host a **static website** using **GitHub Pages**.  
The main goal of this task was to learn how to deploy a simple HTML and CSS website on GitHub for free.  
By the end of this activity, I successfully created, pushed, and hosted a live website accessible through a GitHub Pages URL.

---

## 🎯 Objective
The objective of this project was to deploy a **static HTML website** using **GitHub Pages** and understand the basic process of web hosting and version control using Git and GitHub.

---

## 🧰 Tools Used
- **Git** – For version control  
- **GitHub** – To host the repository and manage code  
- **GitHub Pages** – For free static website hosting  
- **VS Code / Notepad++** – For editing HTML and CSS files  

---

## 🧩 Step-by-Step Explanation

### **1️⃣ Project Creation**
I began by creating a new folder named `my-static-site` on my local computer. This folder contained all the website files such as HTML, CSS, and the README documentation.

---

### **2️⃣ Creating the HTML File**
Inside the folder, I created a file named `index.html`. This file is the main web page of the site.  
It contained a simple structure with a heading, a short paragraph, and a footer.  
The HTML file defines the basic layout and content of the webpage that visitors see when they open the site.

---

### **3️⃣ Adding Styling with CSS**
To make the page visually appealing, I created another file named `style.css`.  
This file defined the design of the website — including background color, font style, and alignment.  
I linked this CSS file to the HTML page using a `<link>` tag in the `<head>` section.  
After linking, I could open the `index.html` file locally and see the formatted webpage with colors and styling applied.

---

### **4️⃣ Initializing a Git Repository**
Once the files were ready, I opened the terminal in the project directory and initialized a Git repository using the command:
Then, I added all files to Git and made my first commit with a message describing the changes.  
This allowed me to start tracking versions of my project locally.

---

### **5️⃣ Creating and Connecting to a GitHub Repository**
Next, I went to my **GitHub account** and created a new repository named `my-static-site`.  
I did not select any options like README or license while creating it.  
After the repository was created, I linked my local Git project to this remote repository using the following commands:
These commands connected my local project to GitHub and pushed my website files to the remote repository.

---

### **6️⃣ Enabling GitHub Pages**
Once my files were uploaded, I went to my repository’s **Settings** tab and selected **Pages** from the sidebar.  
In the Pages settings, I chose **“Deploy from a branch”** as the source, selected the **main** branch, and set the **root folder ( / )** as the deployment location.  
Then, I clicked **Save**.  
After a few seconds, GitHub automatically deployed my static site and generated a public URL.

---

### **7️⃣ Accessing the Live Website**
After deployment, GitHub provided a link similar to:
By opening this link in a browser, I could view my live website hosted on GitHub Pages.  
Any future changes made to the project and pushed to GitHub are automatically reflected on the live website.

---

### **8️⃣ Customizing and Enhancing the Website**
To make the website more visually attractive, I customized the design by modifying the `style.css` file.  
I added gradient backgrounds, centered text, and changed colors to improve readability.  
This step helped me practice CSS styling and understand how design changes appear instantly once the updated code is pushed to GitHub.

---

## 📸 Example Screenshot
Once the site was deployed, I took a screenshot of the live webpage.  
The screenshot can be added to the project folder and displayed in the README file using:

# 🧠 Learning Outcome
Through this project, I learned:
1. How to create and structure a simple static website using **HTML and CSS**.  
2. How to initialize a **Git repository** and track file changes.  
3. How to connect a local project to a **GitHub repository** and push code.  
4. How to **enable GitHub Pages** and host a website for free.  
5. How to make design changes and redeploy updates automatically.  

This task helped me understand the concept of **continuous deployment for static websites**, a fundamental part of DevOps and cloud-based hosting.


