<p align="center">
  <img src="banner.svg" alt="Kowshik Arko Dey: machine learning for surgical video" width="100%">
</p>

M.Tech in Data Science and AI at IIT Madras. Dual-degree B.Eng. in Electrical and Computer Engineering from the ZJU-UIUC Joint Institute, Zhejiang University (2024).

I work on machine learning for medical video and on the engineering around models. I am looking for entry-level AI, machine learning and data science roles and am open to relocating.

[![Site](https://img.shields.io/badge/Site-itskowshik.github.io-0E3B38?style=for-the-badge)](https://itskowshik.github.io)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Kowshik_Arko_Dey-0E3B38?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/kowshik-d-8595b9453/)
[![Email](https://img.shields.io/badge/Email-kowshikisme@gmail.com-D6324A?style=for-the-badge&logo=gmail&logoColor=white)](mailto:kowshikisme@gmail.com)

## Thesis (in progress)

[**Bleeding_IAE**](https://github.com/ItsKowshik/Bleeding_IAE): temporal detection of bleeding in laparoscopic gastric bypass video (MultiBypass140, 140 videos from two hospitals), supervised by Prof. Vinkle Srivastav.

- Frozen DINOv3 features, a 0.89M-parameter 1-D detector with a pooling pyramid, scored by AP@tIoU against a no-image schedule prior (0.075) and a random network (0.002).
- Control scores 0.172 (2.28x the prior). A zero-initialised spatial adapter reaches 0.216, but only 0.187 averaged over the last 10 epochs, and it transfers worse to the second hospital (0.092 against 0.131 for the control).
- Single seed, validation numbers, test split unused. The write-up lists the bugs found and the two negative feasibility tests for the next phase.

## Projects

| repository | what it is |
|---|---|
| [rewards-ds-lab](https://github.com/ItsKowshik/rewards-ds-lab) | A/B testing with CUPED and uplift, a 30-day user value model checked on later cohorts, and a SQL event pipeline, all on synthetic data with a known true effect; 5 tests |
| [Motor_pricing](https://github.com/ItsKowshik/Motor_pricing) | Motor insurance pricing on 678k real French policies: Poisson GLM against gradient boosting, decile calibration, a held-out-region test for new markets, severity and pure premium; 8 tests |
| [Grounded_RAG](https://github.com/ItsKowshik/Grounded_RAG) | Retrieval-augmented QA that cites sources and refuses, with an evaluation harness, bootstrap intervals and 55 tests |
| [Ad_Variant_Studiio](https://github.com/ItsKowshik/Ad_Variant_Studiio) | Brief to checked ad variants: rules that reject with a reason, a refill loop (fully filled requests 21% to 90%) and a SQLite usage log; model parts are mocked, 39 tests |
| [MLOps_AI](https://github.com/ItsKowshik/MLOps_AI) | Casting defect detection with MLflow, DVC, Airflow, TorchServe, FastAPI, Prometheus and Grafana |
| [LiveImageCaptioning](https://github.com/ItsKowshik/LiveImageCaptioning) | BLIP captioning app with Prometheus, Grafana and Alertmanager monitoring |
| [DL_A3](https://github.com/ItsKowshik/DL_A3) | Transformer for German to English translation from scratch, about 37 BLEU greedy, five ablations |
| [DA6401_Assignmment_2](https://github.com/ItsKowshik/DA6401_Assignmment_2) | Multi-task VGG11 on Oxford-IIIT Pets: classification, localisation, segmentation |
| [DA6401_Assignment1](https://github.com/ItsKowshik/DA6401_Assignment1) | Neural network in NumPy only; 98.16% test accuracy on MNIST |
| [CV_Project](https://github.com/ItsKowshik/CV_Project) | 3D Gaussian Splatting super-resolution competition pipeline |
| [NLP_Project](https://github.com/ItsKowshik/NLP_Project) | BM25 with Rocchio feedback on the Cranfield collection |

## Tools

![Python](https://img.shields.io/badge/Python-0E3B38?style=flat-square&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-0E3B38?style=flat-square&logo=pytorch&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-0E3B38?style=flat-square&logo=scikitlearn&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-0E3B38?style=flat-square&logo=huggingface&logoColor=white)
![MLflow](https://img.shields.io/badge/MLflow-0E3B38?style=flat-square&logo=mlflow&logoColor=white)
![DVC](https://img.shields.io/badge/DVC-0E3B38?style=flat-square&logo=dvc&logoColor=white)
![Airflow](https://img.shields.io/badge/Airflow-0E3B38?style=flat-square&logo=apacheairflow&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-0E3B38?style=flat-square&logo=docker&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0E3B38?style=flat-square&logo=fastapi&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-0E3B38?style=flat-square&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-0E3B38?style=flat-square&logo=grafana&logoColor=white)

Also NumPy, timm, Weights & Biases, Streamlit, Slurm and LaTeX.
