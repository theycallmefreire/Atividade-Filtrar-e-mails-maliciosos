# Atividade Filtrar e mails maliciosos
**Atividade do curso "Ativos, ameaças e vulnerabilidades" da Google**
# 1ª Etapa

## Cenário

Você é analista de segurança em uma empresa de investimentos chamada Imaginary Bank. Um executivo da empresa recebeu recentemente um e-mail de spear phishing que parece vir da diretoria do Imaginary Bank. Spear phishing é um ataque de e-mail mal-intencionado direcionado a um usuário ou grupo de usuários específico, que parece ter sido originado de uma fonte confiável. Nesse caso, o executivo está sendo solicitado a instalar um novo software de colaboração, o ExecuTalk.

O executivo suspeita que esse e-mail possa ser uma tentativa de Phishing porque o ExecuTalk nunca foi mencionado durante a última reunião da diretoria. Ele encaminhou a mensagem à sua equipe para verificar se é legítima. Seu supervisor o encarregou de investigar a mensagem e determinar se ela deve ser colocada em quarentena.

# 2ª Etapa

## Examinar mensagem suspeita:
From: imaginarybank@gmail.org

Enviado: sábado, 21 de dezembro de 2019 15:05:05

Para: cfo@imaginarybank.com

Assunto: RE: Você foi adicionado aos grupos de um executivo

Conglomerações! Você foi adicionado a um grupo de anúncios "Execs"

Faça o download do ExecuTalk em seu computador.

MAC® | Windows® | Android™

Sua equipe precisa de você! Este convite expirará em 48 horas, portanto, aja rapidamente.

Atenciosamente,

ExecuTalk©

Todos os direitos reservados.

---

# 3ª Etapa

## Analise do corpo da mensagem em busca de pistas
  Primeiramente é possivel ver que o remetente está usando um dominio diferente:
  
  @gmail.org -> suspeito
  
  @imaginarybank.com -> real

  Só nesse detalhe já da pra dizer que é um phishing, mas vamos ver as outras tecnicas que usaram para parecer legitimo.
  
  - Uso de titulo do grupo executivo: "Você foi adicionado a um grupo de anúncios **"Execs"** "
  - Uso de Branding da marca: " ExecuTalk© "
  - As opções de download para os principais sistemas operacionais.
  
# 4ª Etapa
## Investigar as opções de download

Os e-mails de phishing geralmente contêm links que redirecionam para sites mal-intencionados ou acionam downloads de malware.

Nesse caso, a mensagem contém três opções de download. Cada uma delas abre este formulário de login:
<img width="1600" height="901" alt="DCFexrjOSaq4j2BMK3sP_w_4e63ea1809024f3cacaadd6f5990ccf1_Jo29Gvbys6sKm5-hHrkywp_mwOM6X67h70m3OCHx-i7G2uHmtJinMfJxL3kKFbaG0w-4KX4ahZG_a7Eqs3Grp-9l4jbeTLcPfYWSuBqrk0OAs95dBXfIXw2qgut7aXe_MS9shwbQJfHOddjjdVj2MQ" src="https://github.com/user-attachments/assets/4d81e08a-d30e-4bb4-8870-a8d9c106011c" />

Aqui, embora tudo pareça oficial, a URL "my.site.net/pwnexecs" certamente não é uma URL corporativa, e entrega que esse formulário é uma armadilha.

# Final

Depois de concluir sua investigação, esse e-mail deve ser colocado em quarentena.
