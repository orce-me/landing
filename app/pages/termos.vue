<script setup>
usePageSeo({
  title: 'Termos de uso | orce.me',
  description:
    'As regras para usar o orce.me, em linguagem simples: conta, planos, pagamento, cancelamento e o que é responsabilidade de cada um.',
  path: '/termos',
})
</script>

<template>
  <LegalPage title="Termos de uso">
    <p>
      Estas são as regras para usar o orce.me. Ao criar uma conta, você concorda
      com elas e com a
      <NuxtLink to="/privacidade">Política de privacidade</NuxtLink>.
    </p>

    <h2>1. Quem somos</h2>
    <p>
      O orce.me é um serviço de {{ legalCompany.name }}, CNPJ
      {{ legalCompany.cnpj }}, com sede em {{ legalCompany.address }}. Fale com
      a gente em {{ legalCompany.email }}.
    </p>

    <h2>2. O que o orce.me faz</h2>
    <p>
      Você monta orçamentos com o seu catálogo, gera o PDF, envia o link ao
      cliente e acompanha a resposta. O orce.me não participa da venda. Preços,
      prazos, garantias e entrega são combinados entre a sua empresa e o cliente
      dela.
    </p>
    <p>
      O Pix que aparece na página do orçamento usa a chave que você cadastrou. O
      dinheiro vai direto para a sua conta. O orce.me não recebe nem confirma
      esse pagamento.
    </p>

    <h2>3. Sua conta</h2>
    <ul>
      <li>
        Você entra com um código enviado ao seu e-mail. Quem tem acesso a esse
        e-mail consegue entrar na conta, então cuide dele.
      </li>
      <li>
        Use os dados verdadeiros da empresa. Você precisa ter autorização para
        agir em nome dela.
      </li>
      <li>
        As pessoas que você convida para a equipe veem os dados da empresa. Você
        pode remover alguém quando quiser.
      </li>
      <li>
        Se você conectar a sua própria IA, a chave dela age em seu nome. Não
        passe essa chave a ninguém. Se ela vazar, desconecte em Conexões.
      </li>
    </ul>

    <h2>4. Planos e pagamento</h2>
    <ul>
      <li>
        O plano grátis não pede cartão. Os limites dele estão no aplicativo.
      </li>
      <li>
        Os planos pagos são mensais. O valor e os limites aparecem no aplicativo
        antes de você contratar.
      </li>
      <li>
        Se um plano pago não for renovado, a empresa volta ao plano grátis no
        fim do período pago. Nada é apagado, mas os limites do plano grátis
        passam a valer.
      </li>
      <li>
        Você pode desistir da contratação em até 7 dias e receber de volta o que
        pagou.
      </li>
      <li>
        Se o preço de um plano mudar, avisamos com pelo menos 30 dias de
        antecedência. A mudança não vale para um período já pago.
      </li>
    </ul>

    <h2>5. A aprovação e a assinatura do cliente</h2>
    <p>
      Quando alguém aprova um orçamento pelo link, registramos a resposta, o dia
      e a hora. Isso mostra que a pessoa com o link aceitou a proposta. Não
      substitui uma nota fiscal.
    </p>
    <p>
      Se o orçamento tiver um contrato, o cliente assina com o nome completo e o
      CPF. Guardamos também o endereço IP, o aparelho e o código que identifica
      o arquivo assinado. É uma assinatura eletrônica sem certificado digital,
      que vale quando as duas partes aceitam assinar assim (Medida Provisória nº
      2.200-2/2001, art. 10, § 2º). O orce.me não confere a identidade de quem
      assina.
    </p>
    <p>
      O contrato é entre a sua empresa e o cliente dela. As cláusulas que o
      orce.me sugere são um modelo geral. Confira com um advogado se elas servem
      para o seu trabalho.
    </p>

    <h2>6. O assistente com IA</h2>
    <p>
      O assistente prepara rascunhos com o que você escreve ou fala, e muda
      clientes, produtos e preços quando você pede. Ele pode errar. Confira
      itens, quantidades e valores antes de enviar: o orçamento enviado é
      responsabilidade da sua empresa.
    </p>

    <h2>7. O que não é permitido</h2>
    <ul>
      <li>Enviar propostas falsas ou se passar por outra empresa.</li>
      <li>Enviar mensagens a pessoas que não pediram um orçamento.</li>
      <li>
        Tentar acessar dados de outras empresas, burlar limites ou prejudicar o
        funcionamento do serviço.
      </li>
    </ul>
    <p>
      Podemos suspender uma conta que faça isso. Sempre que possível, avisamos
      antes.
    </p>

    <h2>8. Seus dados</h2>
    <p>
      O catálogo, os clientes e os orçamentos são da sua empresa. Usamos esses
      dados só para prestar o serviço. Você pode baixar o catálogo em planilha e
      cada orçamento em PDF.
    </p>

    <h2>9. Funcionamento</h2>
    <p>
      Trabalhamos para manter o serviço no ar, mas pode haver falhas e
      manutenções. Guarde em PDF os orçamentos importantes. Se um dia
      encerrarmos o orce.me, avisamos com pelo menos 30 dias de antecedência
      para você baixar os seus dados.
    </p>

    <h2>10. Responsabilidade</h2>
    <p>
      Respondemos pelos danos que causarmos, conforme a lei. Não respondemos
      pelo conteúdo dos orçamentos, pelo que a sua empresa combina com os
      clientes dela, nem por falhas de serviços de terceiros, como o WhatsApp, o
      banco ou a internet.
    </p>

    <h2>11. Como encerrar a conta</h2>
    <p>
      Você pode parar de usar o orce.me quando quiser. Para apagar a conta e os
      dados da empresa, escreva para {{ legalCompany.email }} usando o e-mail da
      conta.
    </p>

    <h2>12. Mudanças nestes termos</h2>
    <p>
      Se fizermos uma mudança importante, avisamos no aplicativo ou por e-mail
      antes de ela valer.
    </p>

    <h2>13. Lei e foro</h2>
    <p>
      Valem as leis do Brasil. O foro é o de {{ legalCompany.city }}. O
      consumidor também pode procurar a Justiça na cidade onde mora.
    </p>
  </LegalPage>
</template>
