<script setup>
usePageSeo({
  title: 'Política de privacidade | orce.me',
  description:
    'Quais dados o orce.me guarda, para quê, com quem compartilha, por quanto tempo e como pedir uma cópia ou a exclusão.',
  path: '/privacidade',
})
</script>

<template>
  <LegalPage title="Política de privacidade">
    <p>
      Esta página explica quais dados o orce.me guarda, para quê, com quem
      compartilha e como você pede uma cópia ou a exclusão.
    </p>

    <h2>1. Quem cuida dos dados</h2>
    <p>
      {{ legalCompany.name }}, CNPJ {{ legalCompany.cnpj }}. Para qualquer
      pedido sobre dados pessoais, escreva para {{ legalCompany.email }}.
    </p>
    <ul>
      <li>
        <strong>Você usa o orce.me.</strong> Nós decidimos como os dados da sua
        conta são tratados. Pela lei, somos a controladora.
      </li>
      <li>
        <strong>Você recebeu um orçamento.</strong> Quem decide sobre os seus
        dados é a empresa que fez o orçamento. Nós cuidamos deles em nome dela,
        como operadora. Fale primeiro com a empresa. Se precisar, escreva para a
        gente e encaminhamos o pedido.
      </li>
    </ul>

    <h2>2. O que guardamos e para quê</h2>
    <dl>
      <dt>Seu nome, e-mail e telefone</dt>
      <dd>
        Para você entrar na conta e para o orçamento mostrar com quem falar.
        Base legal: contrato.
      </dd>
      <dt>
        Dados da empresa: nome, CNPJ ou CPF, telefone, e-mail, endereço, logo e
        chave Pix
      </dt>
      <dd>
        Para preencher os orçamentos, mostrar ao cliente como pagar e cobrar o
        plano. Base legal: contrato.
      </dd>
      <dt>
        Clientes da empresa: nome, CPF ou CNPJ, telefone, e-mail, endereço e
        observações
      </dt>
      <dd>
        Para fazer e enviar os orçamentos, conforme as instruções da empresa que
        cadastrou.
      </dd>
      <dt>Catálogo, orçamentos e PDFs</dt>
      <dd>Para prestar o serviço. Base legal: contrato.</dd>
      <dt>
        Uso da página do orçamento: quantas vezes foi aberta, quando foi a
        última vez, a resposta e o recado do cliente
      </dt>
      <dd>
        Para a empresa saber se o cliente viu e respondeu, conforme as
        instruções dela.
      </dd>
      <dt>
        Assinatura de um contrato: nome, CPF, forma de pagamento escolhida, data
        e hora, endereço IP e aparelho de quem assinou
      </dt>
      <dd>
        Para a empresa provar quem assinou e o que foi assinado, conforme as
        instruções dela. Esses dados saem no contrato assinado, que a empresa e
        o cliente podem baixar.
      </dd>
      <dt>Pedidos ao assistente: o texto e o rascunho criado</dt>
      <dd>
        Para montar o orçamento. Um áudio vira texto e não fica guardado. Base
        legal: contrato.
      </dd>
      <dt>
        Pedidos enviados ao assistente pelo WhatsApp: a mensagem e o telefone
      </dt>
      <dd>Para montar o orçamento e responder a você. Base legal: contrato.</dd>
      <dt>Plano e cobranças</dt>
      <dd>
        Para cobrar o plano. Se você pagar com cartão, os dados dele vão para a
        empresa de pagamento e não ficam guardados no orce.me. Base legal:
        contrato e obrigação legal.
      </dd>
    </dl>

    <h2>3. Com quem compartilhamos</h2>
    <p>Não vendemos dados e não usamos os seus para anúncios.</p>
    <ul>
      <li>
        <strong>Supabase:</strong> banco de dados, login e arquivos, em São
        Paulo.
      </li>
      <li><strong>Hostinger:</strong> servidor do aplicativo.</li>
      <li>
        <strong>Provedores de IA (DeepSeek, OpenAI e TypeSafe):</strong> só
        quando você usa o assistente. Recebem o seu pedido, o áudio para
        transcrever, itens do catálogo e, quando o assistente procura um
        cliente, o nome, o CPF ou CNPJ, o telefone e a cidade dele.
      </li>
      <li>
        <strong>Meta (WhatsApp):</strong> quando você faz um pedido ao
        assistente pelo WhatsApp. O botão de enviar um orçamento abre o seu
        próprio WhatsApp, com a mensagem pronta.
      </li>
      <li>
        <strong>BrasilAPI:</strong> recebe o CNPJ ou o CEP que você digita, para
        buscar os dados públicos da empresa e o endereço.
      </li>
      <li>
        <strong>{{ legalCompany.paymentProvider }}:</strong> nome, CNPJ ou CPF,
        contatos e endereço da empresa e os dados do pagamento, quando você
        contrata um plano pago.
      </li>
      <li>
        <strong>A sua própria IA (Claude, Codex e outras):</strong> só se você
        conectar. Ela lê e muda o que você pedir, com as suas permissões. O que
        acontece com os dados depois disso segue o que você combinou com quem
        faz essa IA.
      </li>
      <li><strong>Bling:</strong> só se você conectar a sua conta.</li>
      <li>Autoridades, quando a lei obrigar.</li>
    </ul>

    <h2>4. Dados fora do Brasil</h2>
    <p>
      Os provedores de IA processam dados em outros países, como Estados Unidos
      e China. Se você não usar o assistente, os dados dos seus clientes não vão
      para eles.
    </p>

    <h2>5. Por quanto tempo</h2>
    <p>
      Guardamos os dados enquanto a conta existir. Depois de um pedido de
      exclusão, apagamos tudo em até 30 dias, menos o que a lei manda guardar,
      como os registros de cobrança.
    </p>

    <h2>6. Cookies</h2>
    <p>
      Não usamos cookies de publicidade nem de rastreamento. O navegador guarda
      só o necessário: a sua sessão no aplicativo e preferências, como o tema
      claro ou escuro.
    </p>

    <h2>7. Segurança</h2>
    <p>
      A conexão é criptografada e cada empresa acessa só os próprios dados. O
      link de um orçamento é longo e aleatório, mas quem tem o link consegue
      abrir a página. Envie só para o cliente.
    </p>

    <h2>8. Seus direitos</h2>
    <p>
      Você pode pedir para confirmar se temos os seus dados, ver, corrigir,
      receber uma cópia, apagar, saber com quem compartilhamos e se opor a um
      uso. Escreva para {{ legalCompany.email }}. Respondemos em até 15 dias. Se
      a resposta não resolver, você pode reclamar à
      <a href="https://www.gov.br/anpd/">ANPD</a>.
    </p>

    <h2>9. Mudanças nesta política</h2>
    <p>
      Se fizermos uma mudança importante, avisamos no aplicativo ou por e-mail
      antes de ela valer.
    </p>
  </LegalPage>
</template>
