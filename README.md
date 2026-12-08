# 1. Introdução

## Contexto

Ataques de força bruta tentam descobrir credenciais por meio de várias combinações. Password spraying é uma variação em que uma ou poucas senhas são testadas contra diferentes contas, normalmente para reduzir a probabilidade de bloqueio por conta.

Este laboratório permite observar esses riscos em serviços deliberadamente vulneráveis, em ambiente isolado e autorizado.

## Objetivo geral

Avaliar, em ambiente controlado, a exposição de mecanismos de autenticação em FTP, aplicações web e SMB, documentando riscos, evidências e medidas de mitigação.

## Objetivos específicos

- Construir uma rede virtual isolada.
- Identificar serviços e versões expostos.
- Entender o uso do Medusa e seus módulos.
- Distinguir brute force de password spraying.
- Avaliar limitações de autenticação web baseada em sessão.
- Recomendar controles de prevenção, detecção e resposta.

## Escopo e limitações

O escopo é limitado às VMs configuradas pelo estudante. Não fazem parte deste trabalho redes corporativas, sistemas públicos, contas reais ou serviços de terceiros. Os resultados dependem das versões e configurações efetivamente instaladas.


# 2. Fundamentação teórica

## Força bruta

Consiste em testar sucessivas combinações de credenciais. A efetividade depende de fatores como tamanho e complexidade da senha, limitação de tentativas, monitoramento e custo de autenticação.

## Password spraying

Consiste em testar uma senha (ou um conjunto muito pequeno) contra várias contas. A defesa exige visão centralizada dos eventos, pois tentativas distribuídas entre usuários podem não atingir o limite individual de bloqueio.

## Enumeração de usuários

É a identificação de nomes de contas válidas. Respostas diferentes para usuários existentes e inexistentes podem facilitar essa descoberta. Em um laboratório, use apenas contas fictícias.

## Medusa

O Medusa é uma ferramenta modular para testes de autenticação em serviços de rede. A disponibilidade e os parâmetros dos módulos variam conforme a compilação e a versão. Consulte `medusa -h` e `medusa -d` no próprio Kali antes de qualquer execução.

## Conceitos defensivos

- Senhas únicas e fortes, preferencialmente gerenciadas por cofre.
- MFA quando tecnicamente disponível.
- Limitação de taxa e atrasos progressivos.
- Bloqueio ou desafio adaptativo, evitando negação de serviço por bloqueio abusivo.
- Alertas para falhas distribuídas e padrões anômalos.
- Protocolos seguros e desativação de serviços desnecessários.


# 3. Metodologia

1. Definir escopo e endereços das VMs.
2. Criar snapshots de estado limpo.
3. Confirmar isolamento de rede.
4. Identificar hosts e serviços com ferramentas de reconhecimento.
5. Selecionar uma conta de teste e uma wordlist curta, criada exclusivamente para o laboratório.
6. Executar um número limitado de tentativas, com baixa concorrência.
7. Registrar logs, horário, ferramenta, versão e resultado.
8. Aplicar ou descrever controles defensivos.
9. Repetir apenas os testes necessários para verificar a mitigação.
10. Restaurar os snapshots e documentar limitações.

## Critérios de sucesso

- A rede está isolada e a conectividade esperada foi confirmada.
- Serviços e versões foram identificados.
- Cada cenário tem evidência sanitizada.
- Os resultados distinguem sucesso, falha e resultado inconclusivo.
- As recomendações estão relacionadas às observações.


# 4. Ataques

# Cenário 1 — FTP

## Objetivo

Avaliar, em ambiente isolado, o risco de credenciais fracas em um serviço FTP de laboratório.

## Pré-requisitos

- Serviço FTP identificado no IP da VM-alvo.
- Conta de teste criada ou fornecida pelo próprio laboratório.
- Wordlist pequena, fictícia e sem senhas reais.
- Snapshot restaurável.

## Verificações

Confirme o módulo disponível:

```bash
medusa -d
```

Consulte a ajuda do Medusa e do módulo FTP:

```bash
medusa -h
```

## Execução controlada

O comando abaixo é um modelo para uma única conta de teste e uma lista curta, exclusivamente no alvo isolado. Substitua os valores pelos dados do laboratório e confirme a sintaxe do módulo na versão instalada:

```bash
medusa -h 192.168.56.20 -u usuario_teste -P ../wordlists/passwords-example.txt -M ftp -t 1
```

Não aumente a concorrência nem utilize listas extensas. Se o módulo ou a opção não existir na sua versão, interrompa e consulte a ajuda local.

## Evidências

Registre serviço/versão, usuário fictício, quantidade de entradas da lista, duração, resultado e logs. Oculte qualquer senha que apareça na saída antes de publicar.

## Análise

Explique se o serviço aceitou ou recusou as credenciais de teste e quais controles poderiam reduzir o risco. Não conclua que existe vulnerabilidade apenas porque o serviço está aberto.

# Cenário 2 — Formulário DVWA

## Objetivo

Compreender os desafios de testar autenticação web automatizada e observar mecanismos de proteção.

## Etapas

1. Acesse o DVWA pelo navegador dentro da rede Host-Only.
2. Confirme manualmente o comportamento de um login válido e de um inválido, usando apenas contas fictícias.
3. Registre nível de segurança, URL local, método HTTP e nomes dos campos, sem capturar valores de cookies ou tokens.
4. Verifique os módulos web disponíveis no Medusa com `medusa -d` e leia a documentação do módulo correspondente.
5. Confirme se o módulo suporta o fluxo real do formulário, inclusive sessão, cookies e tokens.
6. Se não houver compatibilidade, documente a limitação e use a interface manual do DVWA para estudar as defesas. Não invente um comando que pareça funcionar.

## Por que pode falhar

Formulários web podem exigir cookies, tokens anti-CSRF, campos ocultos, redirecionamentos e tratamento específico de respostas. Uma mensagem genérica de sucesso ou falha pode gerar falso positivo.

## Evidências

Inclua capturas sanitizadas da tela, configuração de segurança, comportamento de login válido/inválido e logs pertinentes. Remova cookies, tokens e credenciais.

# Cenário 3 — SMB e password spraying

## Objetivo

Estudar exposição de informações SMB e o risco de reutilização de uma senha fraca entre várias contas fictícias.

## Etapas

1. Confirme a presença do serviço SMB por reconhecimento.
2. Registre versão e configuração observável.
3. Faça enumeração somente com as opções permitidas no laboratório.
4. Use contas fictícias criadas para o exercício.
5. Diferencie no relatório:
   - brute force: várias senhas contra uma conta;
   - password spraying: uma senha de teste contra várias contas.
6. Se o módulo SMB do Medusa estiver disponível, consulte `medusa -d` e a ajuda local antes de planejar um teste mínimo e autorizado.
7. Não execute spraying contra contas reais ou serviços externos.

## Observação técnica

O nome do módulo SMB pode variar conforme a compilação do Medusa (por exemplo, algumas distribuições oferecem `smbnt`). Não copie comandos de outra versão sem verificar a disponibilidade local.

## Evidências e análise

Registre quantidade de contas fictícias, quantidade de tentativas, resposta observada e logs do serviço. Não publique senhas nem hashes. Se a enumeração estiver bloqueada, registre isso como um controle efetivo.

# 5. Defesa

# Defesa — FTP

- Desative FTP simples quando não for necessário.
- Prefira SFTP (SSH File Transfer Protocol) ou FTPS conforme a arquitetura e os requisitos.
- Exija credenciais únicas e fortes.
- Restrinja acesso por firewall e segmentação.
- Desabilite contas anônimas se não forem necessárias.
- Monitore falhas repetidas e origens incomuns.
- Atualize o serviço e remova configurações obsoletas.

Validação: repita somente verificações benignas no laboratório e confirme que o serviço/protocolo e as regras aplicadas correspondem ao esperado.

# Defesa — Política de senhas e autenticação

- Prefira senhas longas, únicas e não reutilizadas.
- Bloqueie senhas conhecidas como comprometidas, quando houver mecanismo para isso.
- Disponibilize gerenciador de senhas.
- Ative MFA em serviços compatíveis.
- Use limitação adaptativa de tentativas e alertas.
- Correlacione eventos por origem, conta, horário e padrão de distribuição.
- Tenha processo de resposta para suspeita de comprometimento: redefinição de credenciais, revogação de sessões e investigação dos logs.

# Defesa — SMB

- Desabilite SMBv1 quando não for necessário.
- Restrinja SMB às redes e máquinas que realmente precisam.
- Bloqueie acesso às portas SMB na borda da rede.
- Desative guest/anonymous access quando não for necessário.
- Use contas individuais, senhas fortes e MFA onde suportado.
- Monitore falhas de autenticação, inclusive distribuídas entre várias contas.
- Aplique atualizações e revise permissões de compartilhamento.


# Defesa — Aplicações web

- Use HTTPS em ambientes reais.
- Implemente limitação de taxa e atrasos progressivos.
- Considere MFA para contas sensíveis.
- Use mensagens de erro que não revelem se o usuário existe.
- Proteja formulários contra CSRF e gerencie sessões com segurança.
- Invalide sessões adequadamente e use cookies `Secure`, `HttpOnly` e `SameSite` conforme o contexto.
- Monitore padrões distribuídos de falhas.
- Evite bloqueio rígido fácil de abusar para causar negação de serviço.


