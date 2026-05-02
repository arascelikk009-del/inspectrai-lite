# InspectrAI Lite
AI-assisted NDT inspection workflow prototype (InspectrAI Lite)

A minimal AI-assisted workflow prototype for industrial NDT (Non-Destructive Testing) inspection.

## Overview

InspectrAI Lite demonstrates how field operations, inspection inputs, and compliance reporting can be connected into a single workflow.

In real industrial environments, these steps are often fragmented:
- field coordination (technicians, tasks, locations)
- inspection interpretation (defects, measurements)
- standards compliance (ISO / ASME reporting)

This prototype connects these layers into a unified interface.

---

## What It Includes

### 1. Field Operations Module
- Simulated GPS-based technician tracking
- Task assignment and filtering (RT, UT, MT, PT, VT, ET)
- Worker profiles (certification status, task list, activity)

### 2. NDT AI Assistant
- Structured inspection input (material, weld type, standard)
- Interactive X-ray visualization (simulated)
- Defect identification interface (porosity, crack, lack of fusion)

### 3. ISO Compliance & Reporting
- Checklist-based compliance logic
- Standard mapping (ISO 17636-1)
- Auto-generated inspection report preview

---

## Important Note

This is a **frontend-only prototype built in ~4 hours**.

- All data is simulated  
- No real AI model is connected  
- No backend or database  
- No real-time GPS  

The goal is to demonstrate **workflow integration and system design**, not production readiness.

---

## Why This Matters

In NDT workflows, the bottleneck is often not detection — but coordination and reporting.

This prototype explores how AI can:
- standardize inspection outputs
- reduce manual reporting effort
- support (but not replace) certified engineers

Final decisions still require **Level 2 / Level 3 NDT engineers**.

---

## How to Use

1. Open the live demo  
2. Navigate between:
   - Field Operations
   - NDT AI Assistant
   - ISO Compliance
3. Interact with:
   - workers on the map
   - defect markers on X-ray
   - compliance checklist and report output

---

## Tech

- Single-file HTML / CSS / JS
- No framework (intentionally minimal)
- Built with AI-assisted development (LLM iteration)

---

## Limitations

- No real computer vision inference  
- No persistence or backend  
- No authentication  
- No regulatory validation  

---

## Next Steps

- Integrate real defect detection model  
- Add backend (e.g. FastAPI + database)  
- Implement audit trail & approval workflow  
- Enable mobile data input from field technicians  

---

## Summary

This project shows how quickly a real-world workflow problem can be prototyped using AI tools.

The key contribution is not the UI — but the **system thinking behind integrating operations, inspection, and compliance into one flow**.
