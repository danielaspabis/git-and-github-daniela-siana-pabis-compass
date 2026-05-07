# Treinamento: Introduçào à Automação de Testes

## Sobre mim
Sou uma profissional em início de carreira na área de Quality Engineering (QE), tendo ingressado na área de Qualidade através do programa de bolsas Scholarship em Quality Engineering pela AI/R e Compass UOL. 

Possuo formação em Análise e Desenvolvimento de Sistemas e ensino técnico em Informática. Atualmente, atuo com testes manuais regressivos e exploratórios e possuo conhecimento de nível básico a intermediário em testes automatizados com Cypress.

Minhas expectativas com este treinamento são positivas, pois acredito que ele irá ampliar minha base técnica, fortalecer minha atuação e contribuir diretamente para a melhoria da qualidade do trabalho. Além disso, acredito que o conhecimento adquirido será proveitoso para todo o time, já que a automação tende a facilitar processos e aumentar a eficiência nas entregas.

## Dicionário Git do QA
| Termo   | Explicação |
|--------|-------------|
| Commit | Salva as alterações de código realizadas. |
| Push   | Envia os commits feitos do repositório local para o repositório remoto. |
| Pull   | Atualiza o repositório local, por meio de mudanças adicionadas ao repositório remoto. |
| Merge  | Une mudanças feitas em uma branch com outra. |
| Branch | Uma ramificação do projeto, utilizada para o desenvolvimento de funcionalidades secundárias, sem afetar o código principal, a priori, disponível na branch main. |

## Comandos Favoritos

### Utilizados Neste Módulo
Inicializar um repositório Git:
```bash
git init
```

Clonar um projeto remoto para o ambiente local:
```bash
git clone <url-do-repositorio>
```

Configurar nome de usuário e e-mail globalmente:
```bash
git config --global user.name "Seu Nome"
git config --global user.email "seu@email.com"
```

Listar todas as branches:
```bash
git branch
```

Criar e trocar para uma nova branch:
```bash
git checkout -b <nome-da-branch>
```

Verificar o estado atual do repositório:
```bash
git status
```

Adicionar um arquivo específico para staging:
```bash
git add <nome-do-arquivo>
```

Salvar alterações localmente:
```bash
git commit -m "mensagem"
```

Enviar alterações locais para o repositório remoto:
```bash
git push origin <nome-da-branch>
```

### Demais Muito Utilizados
Adicionar todos os arquivos para staging:
```bash
git add .
```

Visualizar histórico de commits:
```bash
git log
```

Atualizar o repositório local com o remoto:
```bash
git pull origin <nome-da-branch>
```

Baixar alterações do repositório remoto, sem mesclar:
```bash
git fetch
```

Salvar e recuperar alterações temporariamente:
```bash
git stash
git stash pop
```

Reverter um commit:
```bash
git revert <hash-do-commit>
```