# Estudo e Reflexão: Ransomware e Keylogger em Ambiente Controlado

> Documento de estudo produzido como parte do desafio prático sobre malwares simulados (Ransomware e Keylogger), com foco em compreensão técnica e estratégias de defesa — fins exclusivamente educacionais.

## 1. Introdução

Este documento registra o entendimento sobre o funcionamento de duas ameaças digitais clássicas — **ransomware** e **keylogger** — e discute, em profundidade, as medidas de prevenção e defesa aplicáveis a cada uma. O objetivo é demonstrar compreensão prática de como essas ameaças operam e como se proteger delas, sem implementar ou distribuir código de ataque funcional.

## 2. Ransomware: como funciona

Um ransomware típico segue um ciclo de vida bem definido:

1. **Infecção**: entrega via phishing (anexo malicioso), exploração de vulnerabilidade exposta na rede, ou drive-by download.
2. **Execução e persistência**: o malware se instala e garante que será executado novamente após reinicialização (chaves de registro, tarefas agendadas, serviços).
3. **Descoberta**: mapeia arquivos locais e compartilhamentos de rede acessíveis, priorizando extensões de documentos, planilhas, bancos de dados e backups.
4. **Criptografia**: usa criptografia híbrida — uma chave simétrica (AES) rápida para cifrar os arquivos em massa, e uma chave assimétrica (RSA) para proteger a chave simétrica, que só o atacante consegue decifrar com sua chave privada.
5. **Nota de resgate**: deixa um arquivo de texto/HTML explicando o sequestro, valor exigido (geralmente em criptomoeda) e instruções de pagamento.
6. **Exfiltração (dupla extorsão)**: variantes modernas também copiam dados sensíveis antes de criptografar, ameaçando vazá-los publicamente mesmo que o resgate seja pago.

### Indicadores de comprometimento (IOCs)

- Pico repentino de operações de leitura/escrita em disco, afetando muitos arquivos em pouco tempo.
- Extensões de arquivo alteradas em massa (`.docx` → `.docx.locked`, por exemplo).
- Criação de arquivos de nota de resgate em múltiplos diretórios.
- Tentativas de deletar cópias de sombra (*shadow copies*) ou backups locais.
- Tráfego de rede incomum para endereços desconhecidos (comunicação com C2).

## 3. Keylogger: como funciona

Um keylogger é um software (ou hardware) que captura as teclas digitadas pelo usuário, geralmente de forma oculta:

1. **Instalação furtiva**: assim como o ransomware, costuma chegar via engenharia social, anexos maliciosos ou bundled com software pirata.
2. **Captura de entrada**: intercepta eventos de teclado no nível do sistema operacional (hooks de baixo nível no Windows, por exemplo, ou acesso a dispositivos de entrada no Linux).
3. **Armazenamento local**: grava as teclas capturadas em um arquivo, geralmente oculto ou com nome disfarçado, por vezes com timestamp e nome da janela ativa para dar contexto (ex: capturar credenciais digitadas especificamente em uma página de login).
4. **Técnicas de furtividade**: esconder o processo da lista de tarefas, nomear o executável como um processo legítimo do sistema, desativar logs, rodar sem janela visível.
5. **Exfiltração**: envio periódico do arquivo capturado para o atacante — por e-mail (SMTP), upload para um servidor remoto, ou canais como FTP/HTTP.

### Indicadores de comprometimento (IOCs)

- Processo desconhecido com hook de teclado ativo.
- Tráfego de saída periódico e regular para destinos não corporativos (padrão de exfiltração automatizada).
- Arquivos de log crescendo continuamente em diretórios temporários ou ocultos.
- Conexões SMTP de saída originadas de processos que normalmente não enviariam e-mail.

## 4. Reflexão sobre Defesa

### 4.1 Antivírus / Antimalware

- **Detecção por assinatura**: compara hashes e trechos de código com bases de malware conhecidas. Eficaz contra ameaças já catalogadas, mas falha contra variantes novas ou ofuscadas.
- **Detecção comportamental/heurística**: monitora padrões de comportamento em tempo real — um processo que criptografa centenas de arquivos em segundos (ransomware) ou que se registra como hook de teclado (keylogger) aciona alertas mesmo sem assinatura conhecida.
- **EDR (Endpoint Detection and Response)**: vai além do bloqueio, registrando a cadeia completa de eventos (qual processo criou qual arquivo, qual se injetou em qual) para investigação pós-incidente e resposta automatizada, como isolar a máquina da rede.

### 4.2 Firewall

- **Contra ransomware**: bloqueia comunicação com servidores de comando e controle (C2) usados para buscar chaves de criptografia ou confirmar o pagamento; limita movimento lateral, dificultando a propagação para outras máquinas da rede.
- **Contra keylogger**: a inspeção de tráfego de saída (*egress filtering*) pode detectar e bloquear o envio não autorizado do arquivo de log capturado, especialmente quando a porta/protocolo usado é atípico para aquela máquina.
- **Segmentação de rede**: isolar sistemas críticos da rede geral reduz o raio de propagação em caso de infecção.

### 4.3 Sandboxing

- **Isolamento de execução**: arquivos suspeitos (anexos, downloads) podem ser executados primeiro em ambiente isolado, revelando comportamento malicioso antes de atingir o sistema real.
- **Contêineres e máquinas virtuais**: aplicando esse princípio ao próprio estudo, os experimentos devem rodar em VM isolada, sem acesso à rede real ou com rede estritamente controlada, garantindo que nada escape do ambiente de teste.
- **Privilege separation**: processos rodando com o mínimo de privilégio necessário (não como administrador/root) limitam o dano possível mesmo em caso de execução de código malicioso.

### 4.4 Conscientização do usuário

- **Phishing como vetor principal**: a maioria das infecções de ransomware e keylogger começa com um clique em anexo ou link malicioso. Treinamento para reconhecer e-mails suspeitos é uma das defesas mais custo-efetivas.
- **Política de backup 3-2-1** (3 cópias dos dados, em 2 mídias diferentes, 1 delas offline ou imutável): a defesa mais eficaz contra ransomware não é impedir 100% das infecções — algo praticamente impossível —, mas garantir que pagar o resgate nunca seja necessário porque os dados podem ser restaurados.
- **MFA (autenticação multifator)**: mitiga diretamente o impacto de um keylogger capturar uma senha, já que o atacante ainda precisaria do segundo fator para acessar a conta.
- **Menor privilégio e atualização constante de software**: reduz a superfície de exploração de vulnerabilidades frequentemente usadas por esses malwares para se instalar.

## 5. Conclusão

Tanto ransomware quanto keyloggers exploram uma combinação de vulnerabilidades técnicas e falhas humanas. A defesa eficaz não depende de uma única camada, mas de **defesa em profundidade**: antivírus/EDR para detecção, firewall e segmentação para conter propagação e exfiltração, sandboxing para testar o desconhecido com segurança, e conscientização do usuário para reduzir a superfície de ataque na origem — o fator humano continua sendo o vetor de entrada mais explorado por ambas as ameaças.


