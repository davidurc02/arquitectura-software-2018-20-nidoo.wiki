[Inicio](https://github.com/davidurc02/arquitectura-software-2018-20-nidoo/wiki)

# Priorización de Atributo de Calidad / Identificación de Riesgos

| Stakeholder| Latencia| Escalabilidad| Disponibilidad| Seguridad|
| ------------- | :-------------: | :-------------: |:-------------: |:-------------: |
|Persona 1  |3  |3  |5  |3  
|Persona 2  |4  |4  |5  |4
|Persona 3  |4  |4  |4  |2
|Persona 4  |3  |3  |5  |4
|Persona 5  |2  |5  |4  |2
|Total      |16 |19 |23 |15
|Peso(Riesgo)|2 |3  |4  |1

# Priorización de ASRs

| Stakeholder| Latencia| Escalabilidad| Disponibilidad| Seguridad|
| ------------- | :-------------: | :-------------: |:-------------: |:-------------: |
|Persona 1  |[HU-L5](https://tree.taiga.io/project/durodriguez-arquitectura-nidoo/us/15?milestone=206059)  |[HU-E1](https://tree.taiga.io/project/durodriguez-arquitectura-nidoo/us/1?milestone=206060)  |  |[HU-S5](https://tree.taiga.io/project/durodriguez-arquitectura-nidoo/us/20?milestone=206063)
|Persona 2  |[HU-L3](https://tree.taiga.io/project/durodriguez-arquitectura-nidoo/us/13?milestone=206059)  |[HU-E2](https://tree.taiga.io/project/durodriguez-arquitectura-nidoo/us/2?milestone=206060)  |[HU-D1](https://tree.taiga.io/project/durodriguez-arquitectura-nidoo/us/6?milestone=206062)  |[HU-S1](https://tree.taiga.io/project/durodriguez-arquitectura-nidoo/us/16?milestone=206063),[HU-S2](https://tree.taiga.io/project/durodriguez-arquitectura-nidoo/us/17?milestone=206063)
|Persona 3  |[HU-L4](https://tree.taiga.io/project/durodriguez-arquitectura-nidoo/us/14?milestone=206059)  |[HU-E3](https://tree.taiga.io/project/durodriguez-arquitectura-nidoo/us/3?milestone=206060)  |[HU-D5](https://tree.taiga.io/project/durodriguez-arquitectura-nidoo/us/10?milestone=206062)  |
|Persona 4  |[HU-L2](https://tree.taiga.io/project/durodriguez-arquitectura-nidoo/us/12?milestone=206059)  |[HU-E4](https://tree.taiga.io/project/durodriguez-arquitectura-nidoo/us/4?milestone=206060)  |[HU-D2](https://tree.taiga.io/project/durodriguez-arquitectura-nidoo/us/7?milestone=206062), [HU-D3](https://tree.taiga.io/project/durodriguez-arquitectura-nidoo/us/8?milestone=206062)  |
|Persona 5  |[HU-L1](https://tree.taiga.io/project/durodriguez-arquitectura-nidoo/us/11?milestone=206059)  |[HU-E5](https://tree.taiga.io/project/durodriguez-arquitectura-nidoo/us/5?milestone=206060)  |[HU-D4](https://tree.taiga.io/project/durodriguez-arquitectura-nidoo/us/9?milestone=206062)  |[HU-S3](https://tree.taiga.io/project/durodriguez-arquitectura-nidoo/us/18?milestone=206063),[HU-S4](https://tree.taiga.io/project/durodriguez-arquitectura-nidoo/us/19?milestone=206063)
|Total      |10 |15 |20 |5

# Priorización de ASRs - Disponibilidad

| | Prioridad Stakeholders | Prioridad Arquitectos | Decisión
| ------------- | :-------------: | :-------------: |:-------------: |
[HU-D1](https://tree.taiga.io/project/durodriguez-arquitectura-nidoo/us/6?milestone=206062)   |10 |7  |2
[HU-D2](https://tree.taiga.io/project/durodriguez-arquitectura-nidoo/us/7?milestone=206062)   |9  |5  |1
[HU-D3](https://tree.taiga.io/project/durodriguez-arquitectura-nidoo/us/8?milestone=206062)   |5  |4  |3
[HU-D4](https://tree.taiga.io/project/durodriguez-arquitectura-nidoo/us/9?milestone=206062)   |4  |4  |4
[HU-D5](https://tree.taiga.io/project/durodriguez-arquitectura-nidoo/us/10?milestone=206062)   |4  |5  |5

* **Prioridad Stakeholders:** Qué tan importante es para el grupo de stakeholders
* **Prioridad Arquitectos:** Que tanta dificultad tiene para los arquitectos lograr el ASR

Seleccionado debido a la combinación de prioridad Alta (8 - 10) para los Stakeholders y Media (4 - 7) o Baja (1 – 3) para los arquitectos, de manera que se pueden enfocar los esfuerzos en temas de gran importancia para los Stakeholders y que la empresa está en la capacidad de cumplir sin tener un alto riesgo.