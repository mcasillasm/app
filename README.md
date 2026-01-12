App de riesgos en cadena de suministro

• Machine Learning • Python • Random Forest 

<img width="417" height="44" alt="image" src="https://github.com/user-attachments/assets/9753ae3d-581f-43ed-9fcf-f8a9a6bbce02" />

Resumen Ejecutivo

Desarrollé un modelo de Random Forest que predice con 95% de precisión qué SKUs presentan alto riesgo operativo en la cadena de suministro de Unilever.
El costo de transporte es el principal predictor (28% de importancia), seguido por disponibilidad, defectos y lead time.
Resultado: 11 SKUs críticos identificados. Se proponen <strong>acciones inmediatas para optimizar costos y calidad.
___________________________________________________________________________________________________________________________________________________________
Flujo de Proyecto

<img width="387" height="353" alt="image" src="https://github.com/user-attachments/assets/2390ba42-aa7f-42a8-ad84-5e6c20ca2a1f" />

Código Clave

1. Creación de la Etiqueta de Riesgo
   
<img width="357" height="113" alt="image" src="https://github.com/user-attachments/assets/a5174202-2b65-4005-a993-263ebda3842c" />

Exploración de datos

<img width="468" height="249" alt="image" src="https://github.com/user-attachments/assets/a7698214-76a6-4a6d-8328-3f2313e75662" />

<img width="540" height="308" alt="image" src="https://github.com/user-attachments/assets/8aee4e18-69e8-4359-9d59-0c4c140c3273" />

<img width="491" height="307" alt="image" src="https://github.com/user-attachments/assets/d8f53554-7eb5-49fb-9f13-bcb4f8401188" />

___________________________________________________________________________________________________________________________________________________________
2. Entrenamiento del Modelo Random Forest 

<img width="321" height="180" alt="image" src="https://github.com/user-attachments/assets/7048fafe-693a-42c2-b028-f7e580a4a3d7" />


Modelo Predictivo

<img width="544" height="316" alt="image" src="https://github.com/user-attachments/assets/d7922bbf-5dab-4b51-8fae-c195f1605879" />
___________________________________________________________________________________________________________________________________________________________
3. Factores clave de riesgo 

<img width="377" height="111" alt="image" src="https://github.com/user-attachments/assets/f2f853ac-0df2-4a2a-8137-44686ae53ee1" />

Resultados clave

<img width="473" height="98" alt="image" src="https://github.com/user-attachments/assets/64b1009a-b09d-492c-adc6-ba475c284abd" />

___________________________________________________________________________________________________________________________________________________________
Riesgo: Costo vs. Defectos 

Recomendaciones de Negocio 

Negociar rutas con costo de transporte > $600
Auditar Supplier 5 (tasa de defectos: 2.78%)
Aumentar stock en SKUs con disponibilidad < 30
Usar transporte aéreo para lead time > 25 días
Priorizar skincare (40% del portafolio)

Demo Interactiva Streamlit app

<img width="631" height="498" alt="image" src="https://github.com/user-attachments/assets/84e07001-2352-4ef7-b573-714ae92dd656" />



