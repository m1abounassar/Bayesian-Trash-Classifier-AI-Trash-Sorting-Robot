# 🧠 Trash Sorting Robot (Bayesian Inference Simulation)

A simulated **intelligent trash-sorting robot** that classifies waste into the correct bins using **Bayesian inference**, **probabilistic modeling**, and **sensor data**.  
Built as part of a Jupyter Notebook project, this system demonstrates how AI-driven decision-making can mimic real-world robotics logic for sustainability applications.

---

## 🚀 Project Overview

This project models a robot that sorts trash into five categories — **cardboard, paper, cans, scrap metal, and bottles** — based on simulated sensor readings.  
It combines **discrete** and **continuous (Gaussian)** conditional probabilities to infer the most likely category of an item and makes optimal decisions using a **cost-based decision model**.

### 🧩 Key Concepts
- **Bayesian Inference** – Combines prior probabilities with sensor likelihoods to update beliefs.
- **Probabilistic Sensors** – Simulated sensors measure:
  - 🧲 *Conductivity* (metal detection)  
  - 📸 *Visual Detection* (object type recognition)  
  - ⚖️ *Weight* (Gaussian continuous input)
- **Decision Theory** – Chooses the optimal sorting action using expected cost minimization.

---

## 🧪 Core Features

| Feature | Description |
|----------|-------------|
| 🧮 **DiscreteDistribution & DiscreteConditional** | Models probability distributions and conditional dependencies |
| 📊 **GaussianConditional** | Represents continuous sensor data (weight) |
| 🔁 **Bayesian Updating** | Combines multiple sensor likelihoods to compute posterior probabilities |
| ⚙️ **Cost-Based Decision System** | Selects the bin with the lowest expected sorting cost |
| 🧠 **Log-Normal Fitting** | Fits a log-normal distribution to better represent weight measurements |

---

## 🧰 Tech Stack
- **Python 3**
- **NumPy**
- **Jupyter Notebook / Google Colab**
- **Matplotlib** *(optional, for visualization)*
- **Probability & Statistics Concepts** (Bayesian inference, Gaussian modeling)

---

## 📈 Example Workflow

1. **Sample trash category** based on priors.  
2. **Generate sensor data** — weight, conductivity, and detection signals.  
3. **Compute likelihoods** from each sensor model.  
4. **Apply Bayes’ theorem** to calculate posteriors.  
5. **Make decision** using expected cost minimization.  
6. **Output action:** place item in *glass_bin*, *metal_bin*, or *paper_bin*.

---

## 📂 File Structure
📁 Trash-Sorting-Robot/
├── trash_sorting_robot.ipynb # Main Jupyter Notebook
├── README.md # Project documentation

---

## 🧠 Learning Outcomes
- Understanding **Bayesian reasoning** in AI decision systems  
- Applying **probabilistic models** to real-world robotics scenarios  
- Implementing **sensor fusion** and **expected cost optimization**

---

## 👨‍💻 Author
**Matthew Abounassar**  
Georgia Institute of Technology  
📧 [mabounassar3@gatech.edu email]

---

## 🏁 Future Enhancements
- Add **visualization dashboard** for sensor confidence and decision results  
- Simulate **real-time sensor noise**  
- Deploy interactive **web demo** using Streamlit or Flask

---

⭐ *If you found this project interesting, consider starring the repo!*
