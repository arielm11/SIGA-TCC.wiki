# 📋 Requisitos Funcionais e Regras de Negócio

O comportamento do **SIGA-TCC** é regido por um conjunto estrito de Requisitos Funcionais (RFs) controlados por regras de negócio (RNs) severas em nível de banco de dados e controllers, garantindo a integridade dos processos acadêmicos.

## 🔒 Regras de Negócio Core (RN)
* **RN01 (Unicidade de Vínculo):** Um aluno só pode estar vinculado a um projeto de TCC ativo por vez.
* **RN02 (Trava de Capacidade):** O coordenador não pode designar um aluno para um orientador que atingiu o seu `LimiteOrientandos` ou marcou seu status como `AceitandoOrientandos = false`.
* **RN03 (Segurança do Parecer):** O orientador só está autorizado a emitir o status de "Aceite Final" (Aguardando Defesa) se o aluno tiver realizado com sucesso o upload da sua entrega marcada como `TipoEntrega.Final`.
* **RN04 (Consistência de Status):** Uma banca só pode ser agendada se o TCC correspondente estiver rigorosamente no status `AguardandoDefesa`.
* **RN05 (Composição Mínima de Banca):** O formulário de agendamento exige obrigatoriamente a seleção de, no mínimo, 2 (dois) membros avaliadores adicionais, independentemente de serem professores da casa ou membros externos. O orientador é implícito e não conta nessa métrica.

---

## 🛠️ Requisitos Funcionais Concluídos (Por Perfil)

### 👨‍🎓 Módulo do Aluno
* **RF001 - Proposta de Tema:** Submissão inicial de título, resumo e proposta de orientação.
* **RF006 - Envio de Versão Final:** Upload do arquivo definitivo em formato PDF para validação do orientador.
* **RF012 - Consulta da Banca:** Visualização detalhada de data, horário, local e membros alocados para a sua defesa.

### 👨‍🏫 Módulo do Orientador
* **RF010 - Avaliação de Proposta:** Interface para aceitar ou recusar a orientação de temas pendentes.
* **RF011 - Registro de Acompanhamento:** CRUD completo de atas de reuniões periódicas para acompanhamento da evolução do aluno.
* **RF014 - Emissão de Aceite Final:** Homologação do trabalho, alterando o status do TCC para "Aguardando Defesa" (Aplica a **RN03**).

### 🧳 Módulo do Coordenador (Painel Gerencial)
* **RF015 - Dashboard Analytics:** Painel visual com contagem em tempo real de TCCs ativos, pendentes, aguardando banca e concluídos.
* **RF016 - Designação de Orientador:** Vinculação manual de propostas de alunos órfãos a professores disponíveis.
* **RF017 - Gestão de Capacidade e Externos:** * Controle de chaves de disponibilidade e limites numéricos para professores internos.
    * CRUD completo (com modais ricos no Blazor) para cadastro de avaliadores externos e instituições de origem.
* **RF018 - Agendamento de Banca:** Interface para montagem física da banca, seleção de avaliadores e definição de cronograma (Aplica a **RN05**).
* **RF019 - Registro de Nota Final e Ata:** Formulário multipart para digitação da média final e upload obrigatório do PDF contendo a Ata assinada, promovendo o TCC ao status final de conclusão.

### 🧑‍⚖️ Módulo do Membro da Banca (Avaliador Convidado)
* **RF020 - Visualização de Convites:** Grid dedicado com cards informativos sobre todas as bancas em que o professor está alocado.
* **RF021 - Download de Arquivo Final:** Acesso seguro direto na linha para baixar o PDF submetido pelo aluno para fins de avaliação técnica e leitura prévia.