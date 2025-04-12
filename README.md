# Q-FINSEC: Quantum-AI NoOps Agent for Fraud Detection 🚨💳

**Q-FINSEC** is an advanced AI agent built on a **Quantum-Enhanced NoOps methodology** designed to detect, prevent, and shut down all types of digital fraud and unauthorized financial transactions in real time.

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
