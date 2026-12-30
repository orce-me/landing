<template>
  <section class="faq wrap section" id="duvidas">
    <div>
      <h2>Dúvidas sobre<br /><em>orçamentos online.</em></h2>
    </div>
    <div class="questions">
      <details>
        <summary>
          Como fazer um orçamento de prestação de serviços?<span>+</span>
        </summary>
        <p>
          Identifique o cliente, descreva o escopo, separe materiais e mão de
          obra e confira quantidades, valores e condições. Depois, revise o
          documento antes de enviar.
          <NuxtLink to="/como-fazer-orcamento-de-servicos"
            >Veja o guia com exemplo de orçamento de serviços.</NuxtLink
          >
        </p>
      </details>
      <details>
        <summary>
          O cliente precisa criar conta para aprovar?<span>+</span>
        </summary>
        <p>
          Não. Ele abre o link que você enviou, confere o orçamento no celular e
          toca em aprovar ou recusar. O PDF fica na mesma página.
        </p>
      </details>
      <details>
        <summary>Como recebo pelo Pix?<span>+</span></summary>
        <p>
          Cadastre a chave Pix da empresa uma vez. Depois de aprovar, o cliente
          vê o código com o valor certo, copia e paga no app do banco. O
          dinheiro vai direto para a sua conta e o orce.me não cobra taxa.
          Confira o recebimento no seu banco.
        </p>
      </details>
      <details>
        <summary>Funciona no celular e no computador?<span>+</span></summary>
        <p>
          Sim, com a mesma conta e sem instalar nada. No celular, você também
          pode colocar o orce.me na tela inicial, como um aplicativo.
        </p>
      </details>
      <details>
        <summary>Dá para usar de graça?<span>+</span></summary>
        <p>
          Sim. O plano grátis tem 20 orçamentos por mês e 50 itens no catálogo,
          e não pede cartão.
          <NuxtLink to="/planos-e-precos">Veja o que está incluído.</NuxtLink>
        </p>
      </details>
      <details>
        <summary>
          Quanto tempo leva para fazer o primeiro orçamento?<span>+</span>
        </summary>
        <p>
          Poucos minutos. Com o CNPJ, o orce.me preenche a razão social e o
          endereço da empresa. Depois é só escolher o cliente, colocar os itens
          e enviar.
        </p>
      </details>
      <details>
        <summary>Para quem o orce.me foi feito?<span>+</span></summary>
        <p>
          Para pequenos negócios que vendem produtos e serviços e precisam
          preparar orçamentos com frequência, como instaladores, empresas de
          manutenção e prestadores de serviço.
        </p>
      </details>
      <details>
        <summary>Posso usar meu catálogo atual?<span>+</span></summary>
        <p>
          Sim. Importe a planilha que você já tem, do Excel ou em CSV, e confira
          os preços antes de salvar. Você também pode cadastrar os itens um a
          um.
        </p>
      </details>
      <details>
        <summary>
          O orçamento leva a marca da minha empresa?<span>+</span>
        </summary>
        <p>
          Sim. Configure os dados da sua empresa e a identidade do documento
          para gerar uma proposta profissional em PDF.
        </p>
      </details>
      <details>
        <summary>
          A inteligência artificial define meus preços?<span>+</span>
        </summary>
        <p>
          Os preços vêm do seu catálogo e dos ajustes que você faz no orçamento.
          Você confere os itens e os valores antes de finalizar a proposta.
        </p>
      </details>
    </div>
  </section>
</template>

<style scoped>
.faq {
  border-top: 1px solid var(--color-outline);
  display: grid;
  grid-template-columns: 1fr 1.25fr;
  gap: 70px;
}

.questions details {
  border-bottom: 1px solid var(--color-outline);
}

.questions summary {
  cursor: pointer;
  list-style: none;
  display: flex;
  justify-content: space-between;
  padding: 23px 0;
  font-size: var(--typography-body-md-font-size);
}

.questions summary::-webkit-details-marker {
  display: none;
}

.questions summary span {
  color: var(--color-secondary);
  font-size: 18px;
}

.questions details[open] summary span {
  transform: rotate(45deg);
}

.questions p {
  font-size: var(--typography-body-sm-font-size);
  line-height: var(--typography-body-sm-line-height);
  color: var(--color-on-surface-muted);
  padding-bottom: 22px;
  max-width: 470px;
}

@media (max-width: 760px) {
  .faq {
    grid-template-columns: 1fr;
    gap: 30px;
  }
}

@media (max-width: 760px) {
  .faq {
    gap: 5px;
  }
}

.questions a {
  text-decoration: underline;
  text-underline-offset: 3px;
}
</style>
