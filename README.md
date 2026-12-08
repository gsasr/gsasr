# Gabriel Santa Rosa

**Executivo de RH · People Analytics · AI Builder aplicado a RH**

Trago experiência em gestão de pessoas, cultura e desenvolvimento de lideranças para a construção de ferramentas de IA. Trabalho com fluxos que podem ser testados, com fontes rastreáveis, saídas estruturadas e revisão humana quando o contexto exige.

## Projetos em destaque

### [Agente de onboarding em RH com CrewAI](https://github.com/gsasr/hr-onboarding-agent)

Quando as regras de onboarding estão dispersas, o RH precisa juntar tarefas, responsáveis e prazos antes de cada admissão. O agente monta um checklist por função, vincula cada tarefa à política correspondente e encaminha o resultado para revisão humana. Se faltar um dado obrigatório ou houver políticas conflitantes, o fluxo sinaliza o problema antes de gerar o checklist.

**Experimente a demo com Python 3.12.** Clone o repositório e rode o cenário completo. Os dados e as políticas são fictícios. O modo de demonstração usa regras determinísticas e dispensa chave de API e dependências externas.

```bash
git clone https://github.com/gsasr/hr-onboarding-agent.git
cd hr-onboarding-agent
python onboarding.py completo --demo --formato md
```

[Veja os três cenários da demo](https://github.com/gsasr/hr-onboarding-agent#experimente-em-um-minuto) · [Como rodar com CrewAI](https://github.com/gsasr/hr-onboarding-agent#rodar-com-crewai)

| Projeto | O que você pode ver | Por onde começar |
| --- | --- | --- |
| **[Nora](https://github.com/gsasr/dio-lab-nora-nr1)** | Assistente de orientação sobre NR-1 para RH e SST, com base versionada, citações e avaliação de recusas. | [Casos do conjunto de avaliação](https://github.com/gsasr/dio-lab-nora-nr1/blob/main/data/golden_set.jsonl) · [Métricas](https://github.com/gsasr/dio-lab-nora-nr1/blob/main/docs/04-metricas.md) |
| **[Voice Intake Lab](https://github.com/gsasr/voice-intake-lab)** | Pipeline em Python para transcrever áudio, validar JSON e confirmar o registro com uma pessoa antes de gravá-lo. | [Exemplo de reunião fictícia](https://github.com/gsasr/voice-intake-lab#exemplo-um-registro-de-reuni%C3%A3o-de-rh) · [Workflow de testes](https://github.com/gsasr/voice-intake-lab/actions/workflows/tests.yml) |
| **[DIO Agent na Prática](https://github.com/gsasr/dio-agent-na-pratica)** | Experimento documentado com um agente educacional no Codex e no VS Code, com critérios de avaliação e resultados observados. | [Rubrica de avaliação](https://github.com/gsasr/dio-agent-na-pratica/blob/main/docs/avaliacao.md) · [Validação prática](https://github.com/gsasr/dio-agent-na-pratica/blob/main/docs/validacao-pratica.md) |

## Estudos que orientam os projetos

- **Agentes e aplicações de IA** · Inteligência Artificial na Prática, CrewAI Fundamentals e CI&T — Do Prompt ao Agente.
- **Dados e engenharia** · Bradesco — GenAI & Dados, Python Fundamentals e Formação GitHub Certification.

Os exemplos de RH publicados aqui usam dados fictícios ou fontes públicas.

[LinkedIn](https://www.linkedin.com/in/gabrielsantarosa/) · [Repositórios públicos](https://github.com/gsasr?tab=repositories&type=public)
