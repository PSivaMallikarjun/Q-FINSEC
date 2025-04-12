# Q-FINSEC: Quantum-AI NoOps Agent for Fraud Detection 🚨💳

**Q-FINSEC** is an advanced AI agent built on a **Quantum-Enhanced NoOps methodology** designed to detect, prevent, and shut down all types of digital fraud and unauthorized financial transactions in real time.

![Screenshot 2025-04-12 214928](https://github.com/user-attachments/assets/a894d3e7-7f1b-4e55-bee2-7f59102845a2)
![Screenshot 2025-04-12 215058](https://github.com/user-attachments/assets/d72f6a48-38c4-457b-b184-20996ebd0b1f)
![Screenshot 2025-04-12 214938](https://github.com/user-attachments/assets/f0c3fa62-70ef-4adc-9aca-3deaf2c48e51)
![Screenshot 2025-04-12 215155](https://github.com/user-attachments/assets/6bb3531e-7211-4820-930a-dcd79a0ce286)
![Screenshot 2025-04-12 215144](https://github.com/user-attachments/assets/a1f857b7-1242-4b71-b827-637e1fc422af)
![Screenshot 2025-04-12 215118](https://github.com/user-attachments/assets/9ea3b6d1-98ed-43e9-96e8-ce68f4ab03d8)
![Screenshot 2025-04-12 215352](https://github.com/user-attachments/assets/8c9b8e43-365c-4b1e-b180-632ec57f379f)
![Screenshot 2025-04-12 215341](https://github.com/user-attachments/assets/f7d13b5b-e56a-4d90-9624-4b03700408ed)
![Screenshot 2025-04-12 215327](https://github.com/user-attachments/assets/ad06d20c-434a-418f-89ba-c2856c812a88)
![Screenshot 2025-04-12 215217](https://github.com/user-attachments/assets/115b0c18-063c-42bf-bd36-6382352de29a)


---

## 🔍 What It Does

Q-FINSEC:
- Simulates quantum transaction states to verify signal integrity.
- Uses AI/ML (Neural Networks & Isolation Forest) to detect fraud patterns.
- Auto-halts servers and signals spoofed transactions.
- Enforces cybersecurity measures based on biometric and network patterns.
- Logs activity for law enforcement digital tracing and regulation mapping.

---

## ⚙️ Tech Stack

| Layer             | Technology               |
|------------------|--------------------------|
| Quantum Logic     | Qiskit                   |
| AI/ML             | PyTorch, Scikit-learn    |
| UI                | Gradio                   |
| API Integration   | FastAPI                  |
| Simulation Data   | Pandas, NumPy            |
| Deployment Ready  | Uvicorn                  |

---

## 🧠 Qubit Node Design

| Node | State | Condition                                   |
|------|-------|---------------------------------------------|
| 1    | 🟢     | Payment initialized & passed encryption     |
| 2    | 🟡     | Payment initialized, biometric failed       |
| 3    | 🔴     | Transaction tampered / hijacked             |

---

## 📦 Folder Structure


---

## 🧪 Sample Features Used

- `amount`
- `biometric_score`
- `network_latency`
- `encryption_passed`
- `reroute_signal`

Each transaction is labeled `0` for Legit or `1` for Fraud.

---

## 🚀 How to Run

### UI Mode
```bash
python qfinsec_prototype.py

python qfinsec_prototype.py --api

curl -X POST http://localhost:8000/evaluate \
  -H "Content-Type: application/json" \
  -d '{
    "amount": 1500,
    "biometric_score": 0.8,
    "network_latency": 80,
    "encryption_passed": true,
    "reroute_signal": false
}'
---

