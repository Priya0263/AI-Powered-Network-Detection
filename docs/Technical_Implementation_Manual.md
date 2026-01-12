# AI-Based Network Intrusion Detection System (NIDS)
## Technical Implementation Manual

---

## 1. Introduction

This document serves as the primary implementation guide for the **AI-Based Network Intrusion Detection System (NIDS)**.  
It describes the environment prerequisites, installation steps, configuration process, and execution workflow required to deploy the Machine Learning model along with a real-time monitoring dashboard.

This system is intended for **academic demonstration, research, and prototype development**.

---

## 2. Environment Setup & Prerequisites

To ensure successful deployment, the host machine must meet the following software requirements.

---

### 2.1 Core Software

#### 1. Python Interpreter (Version 3.8 or higher)

- **Source:** Official Python Website (https://www.python.org)
- **Critical Configuration:**  
  During installation, ensure the option **“Add Python to PATH”** is selected.  
  This enables Python commands to be executed directly from the terminal.

#### 2. Integrated Development Environment (IDE)

- **Recommended:** Visual Studio Code (VS Code)
- **Alternatives:** PyCharm, Jupyter Notebook

---

### 2.2 System Tools

- Command Line Interface:
  - Windows: Command Prompt (cmd) or PowerShell
  - macOS/Linux: Terminal

---

## 3. Installation & Configuration

---

### 3.1 Workspace Initialization

1. Navigate to your Desktop or any preferred directory.
2. Create a new directory named:



AI_NIDS_Project


3. Launch **Visual Studio Code**.
4. Select **File → Open Folder** and choose the `AI_NIDS_Project` directory.

---

### 3.2 Dependency Management

The project relies on several Python libraries for data processing, machine learning, visualization, and UI rendering.

#### Installation Steps

1. Open the integrated terminal in VS Code:


Ctrl + `

2. Run the following command:

```bash
pip install pandas numpy scikit-learn streamlit seaborn matplotlib

Library Overview

pandas & numpy: Data manipulation and numerical operations

scikit-learn: Machine Learning implementation (Random Forest Classifier)

streamlit: Web-based dashboard framework

seaborn & matplotlib: Data visualization and plotting

4. Source Code Integration
4.1 Script Creation

Inside the AI_NIDS_Project directory, create a new file named:

nids_main.py


Populate the file with the provided Python source code (project artifacts).

Save the file using:

Ctrl + S

5. Data Management Strategy
5.1 Simulation Mode (Default)

The application includes a built-in traffic data simulator implemented using NumPy.

This mode allows the system to function immediately without requiring external datasets.

No additional configuration is required to enable simulation mode.

5.2 Production Mode (Real-World Dataset)

For advanced demonstrations, the system supports the CIC-IDS2017 benchmark dataset.

Steps for Integration

Dataset Source:
Download CSV files from the UNB CIC Dataset Repository.

File Placement:
Move the downloaded .csv file into the project root directory:

AI_NIDS_Project/


Code Modification:
In nids_main.py, locate the load_data() function and replace the simulation logic with:

df = pd.read_csv('Friday-WorkingHours-Afternoon-DDos.pcap_ISCX.csv')

6. Execution & Operation
6.1 Launching the Application

Ensure the terminal is pointing to the project directory:

AI_NIDS_Project


Execute the following command:

streamlit run nids_main.py


The application will start a local server and automatically open a browser at:

http://localhost:8501

6.2 Operational Workflow

Dashboard Overview:
Review the project description and interface.

Model Training:
Click “Train Model Now” from the sidebar to train the Random Forest classifier.

Live Traffic Simulation:
Use the Live Traffic Simulator to input packet parameters and test intrusion detection.

7. References & Technical Resources

Programming Language: Python Documentation – https://docs.python.org

IDE: Visual Studio Code

Dataset: CIC-IDS2017 – Canadian Institute for Cybersecurity

UI Framework: Streamlit Documentation

Machine Learning Algorithm: Scikit-Learn Random Forest Classifier

8. Troubleshooting

Issue	Solution
'streamlit' is not recognized	Python not added to PATH. Reinstall Python or use python -m streamlit run nids_main.py
ModuleNotFoundError	Ensure all dependencies are installed using pip
Browser does not open	Manually navigate to http://localhost:8501

9. Conclusion

This technical implementation manual provides all necessary steps to deploy and operate an AI-driven Network Intrusion Detection System.
By following this guide, users can successfully run a functional prototype capable of training machine learning models and detecting simulated network anomalies, making it suitable for academic evaluation and further research development.