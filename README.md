# Laboratório de processo com agentes

Um laboratório para a turma ver três agentes dividindo o trabalho: um escreve a especificação, outro o código e um terceiro os testes. A página confere o resultado no próprio navegador.

**[Abrir o laboratório](https://pedrosatin.github.io/laboratorio-processo-agentes/)**

- **Teste independente.** O agente que testa recebe só a especificação, sem ver o código.
- **Conferência automática.** O verificador executa o código, os casos do agente e uma suíte de referência.
- **Reserva para a aula.** Se o Dify falhar, a página traz uma alternativa com chat.

Atividade A8 de Tecnologias Emergentes em Engenharia de Software (ESOFT8), 15/10/2026.

<details>
<summary>Arquivos e workflows do Dify</summary>

- `index.html`: roteiro, cenários e verificador. O verificador roda o código do coder em um Web Worker do navegador, executa os casos do tester e a suíte de referência e aplica os gates do cenário. Se o Dify falhar, a página traz a reserva com chat.
- `dify/a8-spec-coder-tester.yml`: workflow do Dify com os agentes spec, coder e tester. O tester recebe só a especificação.
- `dify/a8-spec-coder-tester-sequencial.yml`: mesma configuração, com tester e coder em sequência.

</details>

<details>
<summary>Abrir no seu computador</summary>

Sirva a pasta por HTTP e abra `http://localhost:8000`:

```bash
python3 -m http.server
```

Módulos ES e workers não carregam por `file://`.

</details>
