# Fundamentos de Cibersegurança

Arquivo de conhecimento do **DIO Agent** com conceitos essenciais para apoiar análises defensivas e a skill `vulnerability-analysis`.

## 1. Vulnerabilidade, Ameaça e Risco

Uma analogia simples ajuda a diferenciar os três termos:

- **Vulnerabilidade:** é a fraqueza ou brecha existente (ex.: uma porta sem tranca, uma senha fraca ou um código que não valida entradas).
- **Ameaça:** é o agente ou evento que pode explorar essa fraqueza (ex.: alguém mal-intencionado, malware ou falha acidental).
- **Risco:** é a combinação da **probabilidade** de uma ameaça explorar a vulnerabilidade com o **impacto** que isso causaria.

Em segurança, o objetivo é **reduzir o risco** corrigindo vulnerabilidades, dificultando a exploração e diminuindo o impacto.

## 2. Tríade CIA (Confidencialidade, Integridade e Disponibilidade)

Toda análise de impacto observa quais pilares foram afetados:

- **Confidencialidade:** garantir que informações sejam acessadas apenas por pessoas ou sistemas autorizados.
- **Integridade:** garantir que dados e sistemas não sejam alterados de forma indevida ou não autorizada.
- **Disponibilidade:** garantir que sistemas e dados estejam acessíveis quando pessoas autorizadas precisarem deles.

## 3. Escala e Matriz de Risco (Padronização)

Para comparar cenários de forma consistente, use esta matriz simples:

### Impacto
- **Baixo:** efeito mínimo, dados públicos, sem indisponibilidade relevante.
- **Médio:** impacto limitado a parte do sistema ou poucos usuários/dados internos.
- **Alto:** exposição de dados sensíveis, alteração relevante ou parada importante.
- **Crítico:** comprometimento amplo de contas, vazamento severo ou paralisação total.

### Probabilidade
- **Baixa:** exige condições raras ou acesso restrito; controles fortes já reduzem a chance.
- **Média:** possível com esforço moderado ou em cenários parciais de exposição.
- **Alta:** ativo muito exposto ou falha fácil de ocorrer na ausência de controles básicos.

### Matriz Impacto × Probabilidade

| Impacto \ Probabilidade | Baixa | Média | Alta |
| --- | --- | --- | --- |
| **Crítico** | Média | Alta | Crítica |
| **Alto** | Média | Alta | Alta |
| **Médio** | Baixa | Média | Média |
| **Baixo** | Baixa | Baixa | Média |

> Esta matriz é uma simplificação didática para priorização em estudos e laboratórios. Em ambientes corporativos, ela é adaptada à política de risco da organização.

## 4. Boas Práticas Defensivas Essenciais

- **Consultas parametrizadas e validação de entrada:** evitam que dados do usuário sejam interpretados como comandos.
- **Princípio do menor privilégio:** conceder apenas as permissões estritamente necessárias para cada usuário, conta ou serviço.
- **Autenticação forte e MFA:** senhas únicas combinadas com autenticação multifator reduzem o risco de acesso indevido.
- **Gestão de segredos:** nunca deixar chaves, tokens ou senhas fixas no código-fonte ou em repositórios públicos.
- **Atualizações contínuas:** manter sistema operacional, bibliotecas e dependências atualizados corrige falhas conhecidas.
- **Firewall e segmentação:** restringir portas e serviços expostos ao mínimo necessário.
- **Logs e monitoramento:** registrar eventos relevantes para detectar anomalias e apoiar investigações.
- **Backups (regra 3-2-1):** manter 3 cópias em 2 mídias diferentes, sendo 1 offline/imutável, e testar a restauração.

## 5. Referências Públicas e Defensivas

- **OWASP Top 10:** riscos mais comuns em aplicações web.
- **CWE (Common Weakness Enumeration):** catálogo público de categorias de fraquezas de software.
- **MITRE ATT&CK (Mitigations):** medidas defensivas organizadas por comportamento adversário.
- **NIST Cybersecurity Framework:** estrutura de identificação, proteção, detecção, resposta e recuperação.
- **Cartilha de Segurança para Internet (CERT.br):** orientações práticas em português.

## 6. Escopo e Ética

- Analise e teste apenas código, arquivos e servidores próprios ou de laboratório expressamente autorizado.
- Mantenha sempre foco em prevenção, detecção, mitigação e validação defensiva.
