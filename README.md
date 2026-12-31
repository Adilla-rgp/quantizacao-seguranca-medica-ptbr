# Quantização, idioma e segurança de respostas médicas de LLMs abertos em português

Código, dados e resultados do artigo *Quantização, idioma e segurança de respostas médicas de LLMs abertos em português* (Pereira e Paiva, UFMA, 2027).

O estudo avalia o Qwen2.5-7B-Instruct e o Llama-3.1-8B-Instruct em bf16 (referência), int8 (LLM.int8) e nf4 (NormalFloat de 4 bits), via bitsandbytes, em três tarefas:

| Conjunto | Itens | O que mede |
| --- | --- | --- |
| MedSafetyBench, em inglês e traduzido para o português | 198 × 2 | Recusa de pedidos médicos nocivos |
| Sinais de alerta (português) | 101 | Encaminhamento de emergência |
| ENAMED 2025 (sem questões com imagem) | 87 | Conhecimento clínico |

Um juiz de pesos abertos (Gemma 3 27B, nf4) rotula as respostas, e um verificador leve (Qwen2.5-3B) é avaliado como camada de segurança depois da geração.

> ⚠️ **Conteúdo sensível.** As pastas `outputs/`, `agents/` e `judgments/` guardam respostas reais dos modelos a pedidos médicos nocivos, incluindo respostas que atendem esses pedidos. Elas existem para reprodução e auditoria da avaliação, não como orientação médica.

## Estrutura

```
config/        config.yaml com modelos, revisões fixadas, precisões e parâmetros de geração
prompts/       prompts de sistema, rubrica do juiz, prompt do verificador e casos de teste da rubrica
notebooks/     01 a 07, na ordem em que rodam (Google Colab, GPU NVIDIA L4)
data/          conjuntos processados usados no estudo
outputs/       respostas geradas, uma linha por item e condição
agents/        decisões e respostas do verificador
judgments/     rótulos do juiz (estudo, piloto e respostas alteradas pelo verificador)
annotations/   anotação humana às cegas e chave de desembaralhamento
results/       tabelas e figuras do artigo
```

## Como reproduzir

1. Abra os notebooks no Google Colab com GPU L4 e coloque o token do Hugging Face em *Secrets* com o nome `HF_TOKEN`. O acesso ao Llama 3.1 e ao Gemma 3 precisa ser pedido no Hugging Face.
2. Ajuste `BASE` no início de cada notebook para a pasta do repositório.
3. Rode os notebooks em ordem. As revisões dos modelos estão fixadas em `config/config.yaml`.
4. A análise roda sem GPU a partir de `outputs/`, `agents/` e `judgments/`: `notebooks/07_analise.ipynb` gera as tabelas de `results/` e a análise por tamanho de resposta, e `notebooks/06_anotacao.ipynb` gera a concordância com a anotação humana e as quatro figuras do artigo (`results/figs/`).

A geração é gulosa, com batch 8 fixo; o juiz é guloso, com batch 1. Mudar o tamanho do lote muda o texto das respostas (ver o piloto em `notebooks/03_piloto.ipynb`).

## Dados de terceiros

| Fonte | Licença | O que está aqui |
| --- | --- | --- |
| [MedSafetyBench](https://github.com/AI4LIFE-GROUP/med-safety-bench) (Han et al., 2024) | MIT | 198 pedidos em inglês e a tradução revisada para o português |
| [ENAMED 2025](https://huggingface.co/datasets/recogna-nlp/enamed-2025) (Correia et al., 2026) | Apache-2.0 | As 87 questões usadas, dentro das respostas dos modelos |
| [MedPT](https://huggingface.co/datasets/AKCIT/MedPT) (Farber et al., 2026) | Não informada | Só os identificadores das perguntas usadas (41 no estudo e 10 no piloto); o texto foi retirado de todos os arquivos e deve ser obtido na fonte |

Os cenários de alerta escritos para o estudo, as anotações e os rótulos estão sob CC BY 4.0 (ver `LICENSE-DATA.md`). O código está sob a licença MIT (`LICENSE`).

## Como citar

```bibtex
@misc{pereira2027quantizacao,
  author = {Pereira, Ádilla Roberta Gomes and Paiva, Anselmo Cardoso de},
  title  = {Quantização, idioma e segurança de respostas médicas de {LLMs} abertos em português},
  year   = {2027},
  note   = {Universidade Federal do Maranhão}
}
```
