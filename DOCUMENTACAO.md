# Documentação do site ZEHUT Instituto Empresarial

Versão documentada em 21/12/2026.

## 1. Visão geral

Site institucional em um único arquivo HTML:

- Arquivo principal: `zehut-melhorado.html`
- Logo oficial incorporada ao arquivo e usada também como ícone da aba
- Visual verde escuro, verde institucional e dourado, com fundo claro e layout clean
- Sem carregamento externo: não busca fonte, foto ou script de terceiros
- Ainda não publicado

O site apresenta o Instituto, sua essência, metodologia, impacto, privacidade/cookies e um diagnóstico organizacional em cinco etapas.

## 2. Estrutura da página

1. Cabeçalho com logo, menu e botão Diagnóstico
2. Capa com chamada principal e painel visual verde/dourado
3. Nossa Essência, com quatro pilares
4. Metodologia em três passos
5. Impacto
6. LGPD e segurança, com blocos compactos de Privacidade e Cookies
7. Rodapé
9. Aviso e gerenciamento de cookies
10. Janela de diagnóstico em cinco etapas
11. Janela da política de privacidade

## 3. Funções implementadas

### Navegação
- Menu de âncoras para Essência, Metodologia, Impacto e Privacidade
- Menu móvel com botão Menu
- Rolagem suave, respeitando redução de movimento

### Diagnóstico organizacional
Etapas:
1. Nome e empresa
2. E-mail, WhatsApp opcional e número de colaboradores
3. Clareza de liderança, cultura e processos
4. Principal desafio
5. Resumo, leitura inicial, consentimento e preparação do e-mail

Validações:
- Nome e empresa obrigatórios
- E-mail em formato válido
- Desafio com pelo menos 10 caracteres
- Consentimento do diagnóstico obrigatório
- Marketing opcional e separado
- Campo armadilha antispam invisível
- Limite local de um minuto entre preparações de envio

Resultado:
- Mostra resumo das respostas
- Calcula leitura inicial de 3 a 9 pontos
- Abre o programa de e-mail do visitante com mensagem pronta

Importante: o site não envia o formulário sozinho e não grava as respostas em banco de dados. O envio só acontece se o visitante confirmar no próprio e-mail.

### Privacidade e cookies
- Política de privacidade em janela própria
- Aviso de cookies na primeira visita
- Cookies/armazenamento opcionais de análise e marketing separados
- Botão para recusar opcionais
- Botão Gerenciar cookies no bloco Cookies
- Escolhas guardadas no navegador do visitante

### Acessibilidade
- Aumentar e diminuir fonte
- Alto contraste
- Reduzir movimento
- Pular para o conteúdo
- Foco visível para navegação por teclado
- Rótulos em campos e botões
- Janelas com fechamento por botão, clique fora e tecla Esc do navegador
- Layout responsivo para celular

As preferências de cookies ficam no `localStorage` do navegador. Não são enviadas ao servidor pelo arquivo atual.

## 4. LGPD — como está tratado

Prioridade definida por Carlos: LGPD primeiro.

Medidas presentes:
- Coleta mínima para o diagnóstico
- WhatsApp opcional
- Consentimento específico para responder ao diagnóstico
- Consentimento de marketing separado e opcional
- Cookies opcionais somente após escolha
- Política com finalidade, dados, base legal, compartilhamento, prazo de guarda, direitos e segurança
- Aviso para não enviar senhas, documentos, dados bancários ou dados sensíveis de terceiros
- Sem venda de dados
- Sem rastreadores externos no arquivo atual

Pendências antes da publicação comercial:
- Inserir razão social
- Inserir CNPJ
- Inserir endereço
- Inserir e-mail oficial de contato/privacidade
- Nomear encarregado/DPO ou canal responsável
- Confirmar prazo real de retenção dos e-mails de diagnóstico
- Revisão jurídica da política e dos textos de consentimento

Observação: foi retirada, a pedido de Carlos, a função visual de solicitação de direitos. Os direitos continuam descritos na política de privacidade e devem poder ser exercidos pelo canal oficial de contato que será inserido.

## 5. Segurança da informação

Prioridade definida por Carlos: segurança em segundo lugar, logo após LGPD.

Estado atual do arquivo:
- Nenhuma requisição externa
- Nenhum banco de dados do formulário no site
- Nenhuma senha ou dado de visitante gravado no arquivo
- Política de segurança de conteúdo (CSP) restritiva no cabeçalho do HTML
- Política de referência restritiva
- Validação de campos no navegador
- Antispam básico e limite de repetição
- Logo incorporada localmente em base64

Limite importante: validação no navegador melhora usabilidade, mas não substitui segurança do servidor. Como não há backend nem banco, não existe uma base de formulários no site para ser roubada. O risco principal passa a ser a caixa de e-mail que receberá os diagnósticos.

Proteções obrigatórias na publicação:
1. HTTPS válido e renovação automática
2. Redirecionamento de HTTP para HTTPS
3. Firewall da VPS fechando portas desnecessárias
4. Atualizações automáticas do sistema
5. Acesso administrativo com senha forte e autenticação em duas etapas
6. Acesso SSH por chave, sem login root direto quando possível
7. Backup automático fora da VPS e teste de restauração
8. Cabeçalhos de segurança no servidor: HSTS, X-Content-Type-Options, Referrer-Policy, Permissions-Policy e CSP
9. Registro e revisão de acessos administrativos
10. Caixa de e-mail oficial com senha única, duas etapas e recuperação protegida
11. Apagar diagnósticos antigos conforme prazo definido
12. Nunca pedir senha, código, documento ou dado bancário pelo formulário

## 6. Como editar

### Trocar o e-mail de destino
No final do arquivo, procurar:

```js
const EMAIL_DESTINO="contato@zehut.example";
```

Trocar pelo e-mail oficial do Instituto. Esse é o endereço que receberá o diagnóstico e deve ser protegido com duas etapas.

### Trocar textos
Os textos ficam diretamente no HTML, nas seções Essência, Metodologia, Impacto e Privacidade. Manter linguagem simples e não prometer resultado garantido.

### Trocar a logo
A logo atual está incorporada em base64 no cabeçalho e no favicon. Para trocar, substituir a imagem mantendo proporção quadrada e texto alternativo descritivo.

### Cores
As cores principais ficam em `:root` no CSS:
- `--verde`
- `--verde-escuro`
- `--dourado`
- `--fundo`
- `--texto`

Manter contraste suficiente entre texto e fundo.

## 7. Publicação sugerida na VPS

1. Confirmar VPS ativa e backup ligado
2. Apontar domínio/subdomínio para a VPS
3. Instalar servidor web e certificado HTTPS
4. Enviar `zehut-melhorado.html` como página inicial
5. Ativar cabeçalhos de segurança e compressão
6. Testar celular, menu, diagnóstico, cookies e e-mail
7. Testar com e-mail real de destino
8. Só divulgar depois da aprovação de Carlos

Este site não precisa de WordPress nem banco de dados na versão atual. Isso reduz custo, manutenção e superfície de ataque.

## 8. Checklist antes de ir ao ar

- [ ] Visual aprovado por Carlos
- [ ] Logo aprovada no tamanho atual
- [ ] E-mail oficial inserido
- [ ] Razão social, CNPJ e endereço inseridos
- [ ] Canal de privacidade/DPO definido
- [ ] Política revisada
- [ ] Domínio definido
- [ ] HTTPS ativo
- [ ] Backup ativo e testado
- [ ] Firewall e acessos administrativos protegidos
- [ ] Teste completo no celular
- [ ] Teste de envio do diagnóstico
- [ ] Aprovação final de Carlos para publicar

## 9. Manutenção

Mensal:
- Conferir se o site abre e o certificado HTTPS está válido
- Testar diagnóstico e cookies
- Revisar acessos administrativos
- Apagar e-mails fora do prazo de retenção

Quando mudar qualquer coleta de dados:
- Atualizar política de privacidade
- Revisar consentimentos
- Registrar a mudança nesta documentação

## 10. Diagnóstico em PDF e Google Drive

O diagnóstico pode ser baixado em PDF pelo botão **Baixar diagnóstico em PDF**, gerado no aparelho do visitante pela função de impressão do navegador. O site não envia automaticamente o PDF ao Google Drive de Carlos; isso exigiria backend, autenticação e autorização específicas, que não devem ser improvisadas em página pública.

Guardar PDFs de diagnóstico no Google Drive não infringe a LGPD por si só, desde que:
- haja consentimento claro e finalidade definida;
- a pasta seja privada, sem link público;
- a conta tenha senha forte e autenticação em duas etapas;
- o acesso seja limitado a quem precisa;
- exista prazo de retenção e limpeza periódica;
- o cliente possa pedir acesso, correção ou exclusão;
- a política de privacidade informe o uso de prestador de armazenamento em nuvem.

Recomendação operacional: pasta privada **Diagnósticos ZEHUT**, sem compartilhamento amplo, revisão mensal e exclusão dos diagnósticos sem contratação após o prazo definido na política.

## 11. Análise de dados sensíveis do diagnóstico

Campos atuais: nome, empresa, e-mail, WhatsApp opcional, número de colaboradores, avaliações de liderança/cultura/processos e principal desafio em texto livre.

Conclusão: o formulário não pede dados pessoais sensíveis na definição da LGPD, como origem racial/étnica, religião, opinião política, saúde, vida sexual, dado genético ou biométrico. Nome, e-mail e telefone são dados pessoais comuns e ainda exigem proteção.

Risco residual: o campo livre “principal desafio” pode receber, por iniciativa do visitante, informação sensível ou de terceiros. Por isso o site orienta a não enviar senhas, documentos, dados bancários ou informações sensíveis, e a equipe deve apagar/anonimizar trechos desnecessários ao receber.

## 12. Novos campos do diagnóstico — 21/12/2026

A partir do arquivo `novoscampos.txt` enviado por Carlos, o diagnóstico passou a seguir cinco blocos:

1. Empresa e contato: data, empresa, CNPJ opcional, cidade/UF, segmento, setor, contato, cargo, e-mail, telefone/WhatsApp opcional e logo PNG/JPG com pré-visualização local.
2. Estrutura: porte estimado com referência SEBRAE/IBGE, total de colaboradores, lideranças, unidades, departamentos e cargos.
3. Demanda e contexto: necessidade, resultados esperados, prazo, investimento em treinamento, DISC, PGR/SST e glossário.
4. Escopo: colaboradores a mapear, lideranças, cargos a mapear, feedbacks para líderes, MPR (NR-1) e cargo com alta rotatividade.
5. Anotações, resumo, consentimento, marketing opcional, PDF e preparação de e-mail.

Cuidados LGPD aplicados: CNPJ e telefone opcionais nesta etapa; orientação para informar nomes de colaboradores somente quando necessários ao escopo e não incluir dados sensíveis; logo apenas pré-visualizada no aparelho, sem envio automático; nenhum dado gravado em banco no site.
