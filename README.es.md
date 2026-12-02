# Jaime Enrique Lincovil Curivil

**Doctor en Estadística · Inferencia Causal · Docencia y consultoría aplicada**

[English (en)](README.md) · [Português (pt)](README.pt.md) · [简体中文 (zh)](README.zh.md) · Español (es)

[![Web](https://img.shields.io/badge/web-jelincovil.github.io-2563eb?style=flat&logo=googlechrome&logoColor=white)](https://jelincovil.github.io)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-jaime--lincovil--curivil-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/jaime-enrique-lincovil-curivil-973a9b186/)
[![Email](https://img.shields.io/badge/email-outliersj%40gmail.com-6b7280?style=flat&logo=gmail&logoColor=white)](mailto:outliersj@gmail.com)
[![arXiv](https://img.shields.io/badge/arXiv-2609.26776-b31b1b?style=flat)](https://doi.org/10.48550/arXiv.2609.26776)
[![arXiv](https://img.shields.io/badge/arXiv-2608.18354-b31b1b?style=flat)](https://doi.org/10.48550/arXiv.2608.18354)
[![ORCID](https://img.shields.io/badge/ORCID-0000--0003--4633--4033-A6CE39?logo=orcid&logoColor=white)](https://orcid.org/0000-0003-4633-4033)

**Inferencia causal que se puede verificar** — cotas con demostración, resultados reproducibles, código ejecutable. Dirijo el Centro de Inferencia Causal de la Universidad Nacional de Ingeniería (UNI, Perú), dicto docencia de posgrado en inferencia causal y estadística, y asesoro a organizaciones en evaluación de impacto y modelamiento estadístico. Doctor en Estadística (USP, Brasil); 6+ años entregando en Python, R y SQL — desde pipelines efímeros y preservadores de privacidad para datos de salud hasta argumentos formalmente verificados (Lean 4).

**Si mis materiales le sirven para su tesis, su curso o su análisis: dé un star al repo, cítelo o compártalo. Así se difunde este perfil.**

## Empiece aquí

### 🎓 Estudiante de posgrado
- **[DES504 · Inferencia Causal Aplicada con Python](https://github.com/jlincovilc-pe/des504-inferencia-causal)** — curso de maestría UNI: proofs-to-Python, |ATE| ≤ W₁ ≤ W^{G,1}, cada cota verificada con `assert`, semilla 42.
- **[Time Series Forecasting y MLOps](https://github.com/jlincovilc-pe/repositorio-forecasting-data-science)** — curso completo y reproducible: 8 datasets reales, notebooks ejecutados, monografía de 122 páginas.
- **[Plantillas de tesis UNI/APA en Typst](https://github.com/jelincovil/grupo_estudio_inferencia_causal_uni_peru)** — plantillas compilables para tesis de ingeniería y posgrado, en español.

### 🔬 Investigación
- **[Principios de Birnbaum en diagramas de Venn — versión extendida con verificación en Lean](https://doi.org/10.48550/arXiv.2609.26776)** (arXiv:2609.26776)
- **[¿Experiencia mayoral o capacidad municipal?](https://doi.org/10.48550/arXiv.2608.18354)** Evidencia de resultados negativos sobre ejecución presupuestal municipal en Perú (arXiv:2608.18354)
- **[tws-palomar](https://github.com/jelincovil/tws-palomar)** — superficie de comparador en Lean 4 para el certificado del kernel TWS db2 (compañero de `tws-repro`)
- **[La calibración común no es un estimando común](https://github.com/jelincovil/common-calibration-ohie)** — paquete de reproducción OHIE (tests de permutación)
- **[Assessing value-at-risk and expected shortfall predictions](https://periodicos.fgv.br/rbfin/article/view/78758)** — *Brazilian Review of Finance* 17(4), 2019

### 🏢 Organización o equipo
- **Evaluación de impacto y modelamiento estadístico** — estudios causales con encuestas nacionales (calidad de vida y salud, [caso Instituto Teodoro Wickel](https://github.com/jelincovil/evolucion_encuesta_calidad_vida_salud_nacional_chile/blob/main/estudios_teodoro_wickel_tco/README.md)).
- **Sistemas de datos con privacidad** — pipelines efímeros donde el dato crudo nunca toca disco; solo sobreviven los parámetros aprendidos (Observatorio Comunitario de Datos, UDLA; ganador del fondo interno de innovación).
- **Forecasting y riesgo** — backtesting de VaR / Expected Shortfall en R/Python ([Backtesting-VaR-ES](https://github.com/jelincovil/Backtesting-VaR-ES)).
- Contacto: **outliersj@gmail.com** · [LinkedIn](https://www.linkedin.com/in/jaime-enrique-lincovil-curivil-973a9b186/)

## Cursos y material docente

### Time Series Forecasting y MLOps

**[repositorio-forecasting-data-science](https://github.com/jlincovilc-pe/repositorio-forecasting-data-science)**

Curso profesional y reproducible de forecasting y MLOps: ocho datasets reales, ocho notebooks ejecutados de principio a fin, una monografía de 122 páginas y una presentación interactiva. La tesis del curso es explícita y se documenta experimento por experimento: **la complejidad no garantiza mejora**; en cuatro de los ocho experimentos el baseline ingenuo (seasonal naive, ETS) iguala o apenas es superado por el modelo sofisticado.

### Sistemas de Inteligencia Causal

**[sistemas_inteligencia_causal_estudiante](https://github.com/jlincovilc-pe/sistemas_inteligencia_causal_estudiante)**

ECO-490 / ECON-540 (2026). Dieciséis semanas y 32 sesiones con una división 50 % teoría / 50 % producción. Monorepo con monografía de 32 capítulos, notebooks Serie A (casos de estudio) y Serie B (producción), 27 laboratorios y proyecto final. El eje es la estimación de efectos con machine learning junto con la ingeniería del sistema; la capa de Hugging Face es opcional y todo se ejecuta en local.

### DES504 · Inferencia Causal Aplicada con Python

**[des504-inferencia-causal](https://github.com/jlincovilc-pe/des504-inferencia-causal)**

Maestría en Ciencias e Ingeniería Estadística, UNI. Marco unificador: la **Geometría de la Causalidad Estadística (GCE)**, con la cadena maestra |ATE| ≤ W₁ ≤ W^{G,1}. Treinta y dos capítulos, 32 notebooks, libro en PDF y Jupyter Book. Principio de trabajo **Proofs-to-Python**: cada cota demostrada se verifica con `assert`, semilla 42 y validación obligatoria de supuestos.

### Cursos previos

- **[Statistical programming with R](https://github.com/jelincovil/Statistical_programming_with_R)** — programación estadística en R.
- **[Teoría Estadística aplicada a agentes estadísticos](https://github.com/jelincovil/un_curso_teoria_estadistica)** — fundamentos de teoría estadística para agentes.

### Material complementario

- **[Distribuciones de probabilidad con R (Shiny)](https://github.com/jelincovil/graficos_distribuciones_probabilidad)** — aplicación interactiva para docencia.
- **[datasets_for_teaching](https://github.com/jelincovil/datasets_for_teaching)** — los ocho datasets reales usados en mis cursos.

## Código abierto — trabajo destacado

| Repo | Qué es | Por qué puede importarle |
|---|---|---|
| [des504-inferencia-causal](https://github.com/jlincovilc-pe/des504-inferencia-causal) | Curso de maestría UNI, 32 capítulos + notebooks + libro PDF | Inferencia causal enseñada proof-first, en español y reproducible |
| [repositorio-forecasting-data-science](https://github.com/jlincovilc-pe/repositorio-forecasting-data-science) | Curso Forecasting & MLOps + monografía de 122 págs | Benchmarks honestos: cuándo gana el baseline ingenuo |
| [grupo_estudio_inferencia_causal_uni_peru](https://github.com/jelincovil/grupo_estudio_inferencia_causal_uni_peru) | Plantillas de tesis UNI/APA en Typst + LaTeX | Plantillas compilables para tesis de ingeniería y posgrado |
| [tws-palomar](https://github.com/jelincovil/tws-palomar) | Comparador en Lean 4 para el certificado del kernel TWS db2 | Verificación formal aplicada a kernels estadísticos |
| [prototipo_ml_causal](https://github.com/jelincovil/prototipo_ml_causal) | AIPW, DoWhy, monitor causal + FastAPI con abstención | Cómo se ve el causal ML en producción |
| [Statistical_programming_with_R](https://github.com/jelincovil/Statistical_programming_with_R) | Curso de programación en R para estadística | Material docente probado en aula |

## Consultoría y proyectos aplicados

- **Programa Adulto Mayor, Instituto Teodoro Wickel** — estudio de causalidad sobre calidad de vida y salud a partir de encuestas nacionales. [Caso](https://github.com/jelincovil/evolucion_encuesta_calidad_vida_salud_nacional_chile/blob/main/estudios_teodoro_wickel_tco/README.md)
- **Actividad física en escolares** — modelo logístico multinomial para comparar grupos de estudiantes. [Análisis](https://github.com/jelincovil/physical_activity_school_children/blob/main/README.md)
- **Material particulado PM2.5 en Temuco** — comparación de modelos estadísticos y de machine learning para predicción. [Proyecto](https://github.com/jelincovil/ML_comparisson_mp2.5_Temuco)

## Dirección académica

**Director del Centro de Inferencia Causal**, Universidad Nacional de Ingeniería (UNI), Perú. Líneas de trabajo: inferencia causal aplicada, evaluación de impacto, sistemas de inteligencia causal y formación de posgrado en estadística.

## Difunda este perfil

Si este perfil o mis materiales le resultaron útiles: ⭐ dé star a los repositorios que use, cite los preprints y cursos, y compártalos con su grupo de estudio. Para charlas, colaboraciones docentes o consultoría, escriba a **outliersj@gmail.com**.

## Contacto

- Email: [outliersj@gmail.com](mailto:outliersj@gmail.com)
- LinkedIn: [jaime-enrique-lincovil-curivil-973a9b186](https://www.linkedin.com/in/jaime-enrique-lincovil-curivil-973a9b186/)
- ORCID: [0000-0003-4633-4033](https://orcid.org/0000-0003-4633-4033)
- GitHub: [@jelincovil](https://github.com/jelincovil)
- Web: [jelincovil.github.io](https://jelincovil.github.io)
- Ubicación: Temuco, Chile
