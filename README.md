# Microsoft Build //localhost:jundiai

**Tema:** Introdução aos modelos no Microsoft Foundry: da primeira inferência ao agente implantado
**Local:** Unianchieta - Jundiaí/SP
**Data:** junho 20, 2026 | 9:00 - 12:00 PM (UTC-03:00) Brasília, São Paulo

![Turma do Build //localhost Jundiaí no Unianchieta](fotos/1781987932954.jpg)

## Sobre o evento

Workshop hands-on apresentado no **Microsoft Build //localhost Jundiaí**, no qual os participantes construíram, testaram e implantaram um pipeline de moderação com IA utilizando o **Microsoft Foundry** — da primeira inferência até o agente implantado em produção.

### Cenário: Zava — Moderação com IA

- **O desafio:** a Zava precisa de um sistema de elite para moderar avaliações de produtos, com segurança e precisão em escala global.
- **Seu papel:** você é Serena. Sua missão: construir o pipeline de IA no Microsoft Foundry e garantir a melhor experiência para o cliente.

## Palestrante

**Márcio Rogério Nizzola** — [nizzola.com.br](https://www.nizzola.com.br)

- 4x MVP Microsoft — Developer Technologies
- Principal Architect na CI&T
- Professor na Etec de Itu
- Fundador do Meetup Itu Developers
- Estudando programação desde 1989, vivendo de software desde 1992
- Principais tecnologias: C#, Python, IA, JavaScript, Angular, React, Azure, AWS, PHP, VB

## Conteúdo e Labs

O material completo dos labs está na pasta [Build26-LAB520-get-started-with-models-in-microsoft-foundry-to-build-ai-apps](Build26-LAB520-get-started-with-models-in-microsoft-foundry-to-build-ai-apps/) (branch original: `pt-br-with-key-auth`).

| Lab | Tema | Descrição | Guia |
|-----|------|-----------|------|
| 0 | Configuração do Projeto | Provisionar infraestrutura com `azd auth login` e `azd provision` (Python 3.10+, Azure CLI/AZD, conta Azure) | [lab0](Build26-LAB520-get-started-with-models-in-microsoft-foundry-to-build-ai-apps/docs/lab0-project-setup-pt-br.md) |
| 1 | Descobrir Modelos | Navegar pelo catálogo Foundry: GPT-4o (performance premium) e GPT-4o-mini (velocidade) | [lab1](Build26-LAB520-get-started-with-models-in-microsoft-foundry-to-build-ai-apps/docs/lab1-discover-models-pt-br.md) |
| 2 | Verificar Configuração | Validar `.env`, credenciais Azure e conexão do `AIProjectClient` | [lab2](Build26-LAB520-get-started-with-models-in-microsoft-foundry-to-build-ai-apps/docs/lab2-verifysetup-pt-br.md) |
| 3 | Conectar e Inferir | Primeira inferência via Azure AI Projects SDK, compatível com a API OpenAI | [lab3](Build26-LAB520-get-started-with-models-in-microsoft-foundry-to-build-ai-apps/docs/lab3-connect-and-infer-pt-br.md) |
| 4 | Moderação Inteligente | Classificar conteúdo por severidade (ódio, sexual, autoagressão, violência) e decidir publicar/rejeitar | [lab4](Build26-LAB520-get-started-with-models-in-microsoft-foundry-to-build-ai-apps/docs/lab4-comment-moderation-pt-br.md) |
| 5 | Comparação de Modelos | Comparar GPT-4o vs GPT-4o-mini em qualidade, latência e custo | [lab5](Build26-LAB520-get-started-with-models-in-microsoft-foundry-to-build-ai-apps/docs/lab5-model-comparison-pt-br.md) |
| 6 | Implantar o Agente | Empacotar a moderação como agente hospedado no Microsoft Foundry e validar o endpoint | [lab6](Build26-LAB520-get-started-with-models-in-microsoft-foundry-to-build-ai-apps/docs/lab6-deploy-agent-pt-br.md) |
| 7 | Resumo | Recapitulação, Q&A e próximos passos | [lab7](Build26-LAB520-get-started-with-models-in-microsoft-foundry-to-build-ai-apps/docs/lab7-summary-pt-br.md) |
| — | Limpeza | Remover os recursos do Azure | [cleanup](Build26-LAB520-get-started-with-models-in-microsoft-foundry-to-build-ai-apps/cleanup/CLEANUP-pt-br.md) |

### Exemplo de inferência (Lab 3)

```python
# Inicializa o cliente
client = project_client.get_openai_client()

# Executa a inferência
response = client.chat.completions.create(
    model="gpt-4o-mini",
    messages=[{"role": "user", "content": "Olá!"}]
)
```

## Fotos do evento

| | |
|---|---|
| ![Demonstração do portal Microsoft Foundry](fotos/foto-lab1.png) | ![Participantes durante o lab](fotos/foto-lab2.png) |

Mais fotos e vídeos na pasta [fotos](fotos/).

## Referências e recursos adicionais

- [Documentação oficial do Microsoft Agent Framework](https://learn.microsoft.com/en-us/agent-framework/)
- [Agent Framework Samples](https://github.com/microsoft/Agent-Framework-Samples)
- [Exemplos .NET do Agent Framework](https://github.com/microsoft/agent-framework/tree/main/dotnet/samples)
- [Blog do Agent Framework](https://devblogs.microsoft.com/agent-framework/)

## Contatos

- Site: [nizzola.com.br](https://www.nizzola.com.br)
- Linktree: [linktr.ee/NIZZOLA](https://linktr.ee/NIZZOLA)
- GitHub: [github.com/nizzola](https://github.com/nizzola)
- LinkedIn: [linkedin.com/in/nizzola](https://www.linkedin.com/in/nizzola)
- Medium (100+ artigos sobre .NET): [marcionizzola.medium.com](https://marcionizzola.medium.com)

**Obrigado a todos que participaram!** 🚀