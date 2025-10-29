# Análisis SonarQube - Proyecto Tradio

## Configuración
- SonarQube ejecutándose en Docker Compose
- Base de datos PostgreSQL
- Análisis con SonarScanner CLI

## Resultados del Backend (Django/Python)

### Métricas Generales
<img width="1918" height="868" alt="image" src="https://github.com/user-attachments/assets/cafde2d8-f2db-4441-a0b5-1b2d05890180" />


**Estadísticas:**
- Archivos analizados: 88
- Archivos excluidos: 48
- Lenguajes detectados: Python, CSS, Web

### Vulnerabilidades y Issues
<img width="1916" height="814" alt="image" src="https://github.com/user-attachments/assets/594d850b-9bee-4883-aa9e-ed6108ba8f35" />

### Security Hotspots
<img width="1592" height="751" alt="image" src="https://github.com/user-attachments/assets/1dd88737-e2fc-4b10-9a79-6ab3e963c567" />


### Code Smells
<img width="1919" height="815" alt="image" src="https://github.com/user-attachments/assets/ccb1f1af-b382-4d4e-bfd2-008157e722bc" />

### Measures
<img width="1784" height="791" alt="image" src="https://github.com/user-attachments/assets/2b2fb54f-7977-4785-861c-39b5e1dfe4f1" />


## Resultados del Frontend 
<img width="1919" height="867" alt="image" src="https://github.com/user-attachments/assets/8c80d98b-dffb-413e-b614-09387f90b58a" />

### Vulnerabilidades y Issues
<img width="1915" height="853" alt="image" src="https://github.com/user-attachments/assets/957ccf7c-9f1c-436b-8d9f-ee8a76ae7982" />

### Security Hotspots
<img width="1919" height="865" alt="image" src="https://github.com/user-attachments/assets/3ff992bc-fd89-4bf8-8005-dfec11753ee6" />

### Code Smells
<img width="1917" height="795" alt="image" src="https://github.com/user-attachments/assets/6cce88a6-47e3-43fe-ac88-ffd1a2f27be5" />

### Measures
<img width="1919" height="845" alt="image" src="https://github.com/user-attachments/assets/cc172167-3822-456b-a0a8-60a86cc501cb" />


## Comandos Ejecutados
```bash
# Iniciar SonarQube
docker-compose up -d

# Análisis backend
cd backend
docker run --rm -v "$(pwd):/usr/src" -w /usr/src sonarsource/sonar-scanner-cli

# Análisis frontend 
cd frontend
docker run --rm -v "$(pwd):/usr/src" -w /usr/src sonarsource/sonar-scanner-cli
