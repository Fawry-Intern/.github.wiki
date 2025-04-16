## **Environment setup**

### **Step 1: Repository installation & Docker images**

#### For Linux Users  
Run the [Linux Setup Script](https://github.com/Fawry-Intern/infrastructure/blob/main/linux_setup.sh):
```bash
bash linux_setup.sh
```

#### For Windows Users  
Run the [Windows Setup Script](https://github.com/Fawry-Intern/infrastructure/blob/main/window_setup.ps1) in PowerShell:
```powershell
.\window_setup.ps1
```

---

### **Step 2: Run All Services**

For each service, run:
```bash
mvn spring-boot:run
```

Repeat this for each backend service.

---

### **Step 3: Running the Angular Frontend**

To run the Angular frontend locally:

1. Navigate to the frontend directory:
   ```bash
   cd e-commerce-frontend
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Start the development server:
   ```bash
   ng serve
   ```

By default, the frontend will be available at:  
**http://localhost:4200/**
