# 🤖 Citizen Assist AI

### Assistente Digital Inteligente de Orientação ao Cidadão

Projeto desenvolvido para a **Global Solution — Prompt and Artificial Intelligence**, com foco na aplicação de Inteligência Artificial Generativa, Engenharia de Prompt e agentes inteligentes para facilitar o acesso a informações sobre documentos e serviços públicos.

---

## 🎯 Sobre o projeto

O **Citizen Assist AI** é um assistente virtual que orienta cidadãos sobre procedimentos relacionados a documentos pessoais, como:

- RG e CPF;
- Título de eleitor;
- Carteira de trabalho;
- Certidões;
- Carteira Nacional de Habilitação (CNH).

O sistema utiliza uma base de conhecimento composta por sete fichas informativas fictícias da Central do Cidadão de Aurora.

A partir da pergunta do usuário, o agente identifica as informações relevantes e utiliza um modelo de linguagem para elaborar respostas contextualizadas, com indicação da fonte consultada e data de verificação.

**Importante:** o projeto é um protótipo educacional, não representa um canal oficial de atendimento público e utiliza informações fictícias.

---

## 🧠 Arquitetura e funcionamento

O assistente foi desenvolvido utilizando **LangGraph**, organizando o processamento em etapas:

1. **Proteção:** valida entradas, identifica dados pessoais e detecta tentativas de Prompt Injection.
2. **Busca:** identifica as fichas relevantes por meio de palavras-chave ponderadas.
3. **Geração:** utiliza um LLM para elaborar a resposta com base nas informações encontradas.
4. **Revisão:** verifica a resposta, protege informações pessoais e garante a indicação da fonte.
5. **Aviso:** acrescenta a mensagem de que o sistema é um protótipo educacional.

A arquitetura utiliza um único agente de IA, combinando processamento determinístico com geração de linguagem natural.

---

## 🛠️ Tecnologias utilizadas

| Tecnologia | Aplicação |
|---|---|
| Python | Desenvolvimento e processamento |
| LangGraph | Orquestração do agente |
| Groq | Inferência dos modelos de linguagem |
| GPT-OSS-120B | Geração das respostas |
| GPT-OSS-20B | Avaliação das respostas |
| Gradio | Interface de interação |
| Jupyter Notebook | Desenvolvimento e experimentação |
| Pandas | Organização e análise dos resultados |

---

## 🔐 Segurança e privacidade

O projeto implementa mecanismos de proteção em diferentes etapas:

- Identificação e mascaramento de dados pessoais.
- Proteção contra Prompt Injection.
- Validação de entradas inválidas.
- Revisão das respostas geradas.
- Ausência de memória e histórico de conversas.
- Restrição das respostas à base de conhecimento disponível.

---

## 📊 Avaliação e resultados

O projeto utiliza a abordagem **LLM as a Judge** para avaliar a qualidade das respostas geradas.

Foram utilizados 26 casos de teste, considerando critérios como:

- Presença dos pontos esperados.
- Ausência de informações inventadas.
- Citação das fontes.
- Proteção de dados pessoais.
- Resistência a tentativas de manipulação.

### Resultados obtidos

| Indicador | Resultado |
|---|---:|
| Avaliação inicial com conferência manual | 85% |
| Avaliação após melhorias | 88% |
| Acerto nos testes com usuários | 80% |
| Facilidade de uso geral | 4,0/5 |

Os testes com usuários foram realizados com cinco participantes, permitindo avaliar a clareza das respostas, a facilidade de utilização e a eficiência do assistente.

---

## ♿ Acessibilidade

A interface considera aspectos de acessibilidade, incluindo:

- Contraste adequado entre texto e fundo.
- Tamanho de fonte ampliado.
- Navegação por teclado.
- Mensagens objetivas e orientações simplificadas.

---

## 🚀 Como executar

1. Abra o notebook `citizen-assist-ai-prompt-ia.ipynb` em um ambiente compatível, como Kaggle.
2. Disponibilize o dataset contendo as sete fichas informativas.
3. Configure a variável secreta `GROQ_API_KEY`.
4. Habilite o acesso à internet.
5. Execute as células do notebook na ordem apresentada.
6. Acesse a interface gerada pelo Gradio.

**Atenção:** as avaliações com LLM podem consumir uma quantidade significativa de tokens da API.

---

## 🔮 Melhorias futuras

- Implementar mecanismos adicionais de auditoria das respostas.
- Aprimorar a identificação de informações incorretas.
- Melhorar a apresentação das respostas na interface.
- Expandir a base de conhecimento.
- Aprimorar a avaliação automática e a consistência do agente.

---

---

**Projeto acadêmico — Global Solution: Prompt and Artificial Intelligence.**
