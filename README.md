# 🗣️ Natural Language to SQL Interface

Welcome to the **Natural Language to SQL Interface** project! This initiative is designed to democratize data access by bridging the gap between non-technical staff and complex database systems, enabling users to retrieve information using everyday language instead of writing code.

---

## 📚 Contents
- [📖 About the Project](#-about-the-project)
- [🔧 Key Features](#-key-features)
- [🛠️ Getting Started](#️-getting-started)
- [🚀 Usage](#-usage)
- [🗼 System Architecture](#-system-architecture)
- [📊 Performance Evaluation](#-performance-evaluation)
- [📝 Roadmap](#-roadmap)
- [📄 License](#-license)

---

## 📖 About the Project

In many corporate environments, valuable data is locked away in SQL databases, accessible only to those possessing specific technical skills. This tool breaks down that barrier by translating plain English questions into executable SQL commands, fetching the requested data seamlessly.

It is a versatile solution suitable for diverse sectors, including **finance**, **healthcare**, and **retail** industries.

---

## 🔧 Key Features

- **NLP-Driven Querying** – Translates human questions into precise SQL statements.
- **Seamless MySQL Integration** – Directly connects to MySQL databases for real-time querying.
- **Intuitive Responses** – Converts raw SQL outputs into human-readable answers.
- **End-to-End Pipeline** – Handles data ingestion, query generation, execution, and response delivery.

---

## 🛠️ Getting Started

Follow these steps to set up the project locally.

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/Zeny1303/Text-to-SQL-Chatbot.git
cd Text-to-SQL-Chatbot
```

### 2️⃣ Install Dependencies
Ensure Python is installed, then run:
```bash
pip install -r requirements.txt
```

### 3️⃣ Database Configuration
- Set up your **MySQL** database.
- Create the required schemas and tables.
- Import raw data (e.g., Excel or CSV files) into MySQL.

### 4️⃣ API Credentials
Create a `.env` file in the root directory and add:
```bash
GOOGLE_API_KEY=your_api_key_here
```

---

## 🚀 Usage

### Start the Application
```bash
python main.py
```

### Interact with the System
- Enter a natural language question when prompted.

**Example Input:**
> How many orders were placed by Client X?

**Example Output:**
> Client X has placed 5 orders.

The system automatically generates SQL, executes it, and returns the answer.

---

## 🗼 System Architecture

![Architecture Diagram](./Architecture.png)
The system consists of the following core components:

1. **Raw Data Input** – Data ingestion from sources such as Excel or CSV files.
2. **Structured Storage** – MySQL database for organized and queryable data.
3. **LLM Reasoning Chain** – Large Language Model interprets intent and generates SQL queries.
4. **Result Parsing Layer** – Formats database results into natural language responses.

---

## 📊 Performance Evaluation

The system is evaluated using:

- **Query Accuracy** – Correctness of SQL generated from user intent.
- **Latency** – Time taken from user input to result delivery.
- **User Satisfaction** – Qualitative feedback on clarity and usefulness.

---

## 📝 Roadmap

Planned enhancements include:

- **LLM Agnosticism** – Support for GPT-4, Claude, and other LLMs.
- **Graphical User Interface** – Web UI using Streamlit or Flask.
- **Cloud Deployment** – Hosting on cloud platforms for scalability and accessibility.

---

## 📄 License

This project is licensed under the **MIT License**.  
Refer to the `LICENSE` file for complete terms.

Contributions are welcome! Feel free to open issues, submit pull requests, or suggest improvements.  
