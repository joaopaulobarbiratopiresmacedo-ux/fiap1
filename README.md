# Projeto de Telemetria Aeroespacial

Este repositório contém o sistema de análise de telemetria para validação de decolagem.

##  Tecnologias
- Python 3.x
- Google Colab / Jupyter Notebook

##  Como Executar
1. Clone o repositório.
2. Abra o arquivo `.ipynb` em um ambiente Python.
3. Execute todas as células para ver o diagnóstico.

##  Lógica de Verificação
O sistema analisa 5 parâmetros críticos. Se qualquer um estiver fora da margem de segurança, o protocolo de aborto é acionado automaticamente para garantir a segurança da missão.