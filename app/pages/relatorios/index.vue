<script setup>
const relatorios = [
  {
    "identificadorNavio": {
      "comum": "MSC-SANTOS-001",
      "rebocador": "NAV123456"
    },
    "nomeRebocador": "Rebocador Santos I",
    "tipoMovimentacao": "entrada",
    "janelaSolicitada": "2025-09-02T07:00:00",
    "horaPrevistaRebocador": "08:00:00",
    "horaRealRebocador": "08:00:00",
    "statusRebocador": "executado",
    "statusPraticagem": "realizada",
    "statusAmarracao": "amarrado",
    "statusFinal": "realizada",
    "localAmarracao": "Berço 03",
    "equipeResponsavel": "Equipe Amarração A",
    "observacoesGerais": "Toda a operação do navio MSC-SANTOS-001 foi executada dentro da janela prevista, com manobra bem-sucedida, rebocagem pontual e amarração concluída sem intercorrências.",
    "solucao": "Nenhuma ação corretiva necessária; manter protocolo operacional padrão."
  },
  {
    "identificadorNavio": {
      "comum": "MAERSK-VITORIA-002",
      "rebocador": "NAV123457"
    },
    "nomeRebocador": "Rebocador Guarujá II",
    "tipoMovimentacao": "saida",
    "janelaSolicitada": "2025-09-02T18:30:00",
    "horaPrevistaRebocador": "18:00:00",
    "horaRealRebocador": "18:05:00",
    "statusRebocador": "executado",
    "statusPraticagem": "realizada",
    "statusAmarracao": "desamarrado",
    "statusFinal": "realizada",
    "localAmarracao": "Berço 05",
    "equipeResponsavel": "Equipe Amarração B",
    "observacoesGerais": "Manobra de saída ocorreu com um pequeno desvio de 5 minutos, sem impacto significativo; operação concluída conforme cronograma.",
    "solucao": "Registrar a tolerância de 5 minutos como dentro do previsto; nenhuma ação necessária."
  },
  {
    "identificadorNavio": {
      "comum": "COSCO-BR-003",
      "rebocador": "NAV123458"
    },
    "nomeRebocador": "Rebocador Atlântico III",
    "tipoMovimentacao": "entrada",
    "janelaSolicitada": "2025-09-03T04:20:00",
    "horaPrevistaRebocador": "07:30:00",
    "horaRealRebocador": "09:15:00",
    "statusRebocador": "atrasado",
    "statusPraticagem": "realizada",
    "statusAmarracao": "amarrado",
    "statusFinal": "realizada com atraso",
    "localAmarracao": "Berço 01",
    "equipeResponsavel": "Equipe Amarração C",
    "observacoesGerais": "A operação do navio COSCO-BR-003 teve atraso devido a condições meteorológicas adversas, mas a manobra e a amarração foram concluídas com sucesso.",
    "solucao": "Monitorar condições climáticas e ajustar janelas futuras para reduzir atrasos por meteorologia."
  },
  {
    "identificadorNavio": {
      "comum": "LOG-IN-RIO-004",
      "rebocador": "NAV123459"
    },
    "nomeRebocador": "Rebocador Porto IV",
    "tipoMovimentacao": "saida",
    "janelaSolicitada": "2025-09-04T10:00:00",
    "horaPrevistaRebocador": "10:00:00",
    "horaRealRebocador": null,
    "statusRebocador": "pendente",
    "statusPraticagem": "realizada",
    "statusAmarracao": "desamarrado",
    "statusFinal": "pendente",
    "localAmarracao": "Berço 04",
    "equipeResponsavel": "Equipe Amarração A",
    "observacoesGerais": "A saída do navio LOG-IN-RIO-004 foi aprovada e concluída pela praticagem e amarração, mas o rebocador ainda aguarda autorização da Capitania.",
    "solucao": "Aguardar liberação da Capitania dos Portos e confirmar início da rebocagem para finalizar a operação."
  },
  {
    "identificadorNavio": {
      "comum": "HAMBURG-SANTOS-005",
      "rebocador": "NAV123460"
    },
    "nomeRebocador": "Rebocador Litoral V",
    "tipoMovimentacao": "entrada",
    "janelaSolicitada": "2025-09-04T22:00:00",
    "horaPrevistaRebocador": "19:30:00",
    "horaRealRebocador": null,
    "statusRebocador": "cancelado",
    "statusPraticagem": "realizada",
    "statusAmarracao": "amarrado",
    "statusFinal": "cancelado",
    "localAmarracao": "Berço 06",
    "equipeResponsavel": "Equipe Amarração B",
    "observacoesGerais": "A manobra do navio HAMBURG-SANTOS-005 foi realizada normalmente, porém o rebocador Litoral V teve falha hidráulica e cancelou a operação programada.",
    "solucao": "Providenciar manutenção emergencial do sistema hidráulico e redistribuir a demanda entre rebocadores disponíveis."
  },
  {
    "identificadorNavio": {
      "comum": "MSC-DELAY-006",
      "rebocador": "NAV123461"
    },
    "nomeRebocador": "Rebocador Maré Alta",
    "tipoMovimentacao": "entrada",
    "janelaSolicitada": "2025-09-05T07:30:00",
    "horaPrevistaRebocador": "06:45:00",
    "horaRealRebocador": "06:45:00",
    "statusRebocador": "executado",
    "statusPraticagem": "pendente",
    "statusAmarracao": "aguardando",
    "statusFinal": "pendente",
    "localAmarracao": "Berço 02",
    "equipeResponsavel": "Equipe Amarração C",
    "observacoesGerais": "O navio MSC-DELAY-006 teve a entrada adiada devido à névoa densa, mesmo com a rebocagem pronta e executada dentro do horário.",
    "solucao": "Reprogramar a manobra após dissipação da névoa e coordenar com Capitania e Praticagem nova janela segura."
  },
  {
    "identificadorNavio": {
      "comum": "MAERSK-CANCEL-007",
      "rebocador": "NAV123462"
    },
    "nomeRebocador": "Rebocador Bravo X",
    "tipoMovimentacao": "saida",
    "janelaSolicitada": "2025-09-06T11:00:00",
    "horaPrevistaRebocador": "17:00:00",
    "horaRealRebocador": "17:03:00",
    "statusRebocador": "executado",
    "statusPraticagem": "cancelada",
    "statusAmarracao": "cancelada",
    "statusFinal": "cancelado",
    "localAmarracao": "Berço 01",
    "equipeResponsavel": "Equipe Amarração A",
    "observacoesGerais": "A manobra de saída do MAERSK-CANCEL-007 foi cancelada devido a problema técnico no leme, resultando na suspensão da operação por ordem da Capitania.",
    "solucao": "Aguardar reparo do leme e nova vistoria da Capitania para reagendamento da manobra."
  },
  {
    "identificadorNavio": {
      "comum": "COSCO-AGUARDANDO-008",
      "rebocador": "NAV123463"
    },
    "nomeRebocador": "Rebocador Oceano Azul",
    "tipoMovimentacao": "entrada",
    "janelaSolicitada": "2025-09-06T23:00:00",
    "horaPrevistaRebocador": "09:00:00",
    "horaRealRebocador": "11:30:00",
    "statusRebocador": "atrasado",
    "statusPraticagem": "pendente",
    "statusAmarracao": "pendente",
    "statusFinal": "pendente",
    "localAmarracao": "Berço 04",
    "equipeResponsavel": "Equipe Amarração B",
    "observacoesGerais": "A operação de entrada do COSCO-AGUARDANDO-008 está atrasada por ocupação da janela de atracação; rebocador aguardou liberação de berço.",
    "solucao": "Aguardar desocupação do berço anterior e coordenar nova janela com a praticagem e rebocadores disponíveis."
  },
  {
    "identificadorNavio": {
      "comum": "LOG-IN-RETARDO-009",
      "rebocador": "NAV123464"
    },
    "nomeRebocador": "Rebocador Ponta da Praia",
    "tipoMovimentacao": "saida",
    "janelaSolicitada": "2025-09-07T05:00:00",
    "horaPrevistaRebocador": "12:00:00",
    "horaRealRebocador": null,
    "statusRebocador": "pendente",
    "statusPraticagem": "realizada",
    "statusAmarracao": "desamarrado",
    "statusFinal": "realizada com atraso",
    "localAmarracao": "Berço 03",
    "equipeResponsavel": "Equipe Amarração C",
    "observacoesGerais": "A saída do LOG-IN-RETARDO-009 foi concluída com atraso de mais de 2 horas devido a maré desfavorável e inspeção extra da Receita Federal.",
    "solucao": "Revisar coordenação de janelas conforme maré e agilizar inspeções administrativas antes da liberação."
  },
  {
    "identificadorNavio": {
      "comum": "HAMBURG-EMERGENCIA-010",
      "rebocador": "NAV123465"
    },
    "nomeRebocador": "Rebocador Impacto",
    "tipoMovimentacao": "entrada",
    "janelaSolicitada": "2025-09-08T03:00:00",
    "horaPrevistaRebocador": "20:00:00",
    "horaRealRebocador": null,
    "statusRebocador": "cancelado",
    "statusPraticagem": "realizada",
    "statusAmarracao": "amarrado",
    "statusFinal": "cancelado",
    "localAmarracao": "Berço 02",
    "equipeResponsavel": "Equipe Amarração B",
    "observacoesGerais": "A entrada do HAMBURG-EMERGENCIA-010 ocorreu com urgência médica e foi amarrada em segurança, mas a operação de rebocagem foi cancelada após o rebocador sofrer colisão lateral.",
    "solucao": "Retirar o rebocador Impacto para inspeção estrutural e remanejar recursos para manter disponibilidade operacional."
  }
]

const mapToCardData = (rel, i) => {
  let dateObj = rel.janelaSolicitada ? new Date(rel.janelaSolicitada) : null
  let date = dateObj
    ? dateObj.toLocaleDateString('pt-BR', { timeZone: 'America/Sao_Paulo' })
    : '—'
  let time = dateObj
    ? dateObj.toLocaleTimeString('pt-BR', { hour: '2-digit', minute: '2-digit', timeZone: 'America/Sao_Paulo' })
    : '—'
  let statusMap = {
    'executado': { label: 'Concluído', dot: 'dot-green' },
    'realizada': { label: 'Concluído', dot: 'dot-green' },
    'realizada com atraso': { label: 'Concluído', dot: 'dot-green' },
    'atrasado': { label: 'Pendente', dot: 'dot-yellow' },
    'pendente': { label: 'Pendente', dot: 'dot-yellow' },
    'aguardando': { label: 'Pendente', dot: 'dot-yellow' },
    'cancelado': { label: 'Cancelado', dot: 'dot-red' },
    'cancelada': { label: 'Cancelado', dot: 'dot-red' }
  }

  let keyStatus = (rel.statusFinal || '').toLowerCase()
  let statusInfo = statusMap[keyStatus] || { label: (rel.statusFinal || '—'), dot: 'dot-yellow' }

  return {
    index: i,
    titleId: rel.identificadorNavio?.comum || '',
    time,
    date,
    title: rel.identificadorNavio?.comum || '—',
    dotClass: statusInfo.dot,
    statusText: `Status: ${statusInfo.label}`,
  }
}

const cards = computed(() => relatorios.map(mapToCardData))
</script>

<template>
  <div class="main-content">
    <div class="cards-area">
      <NuxtLink
        v-for="card in cards"
        :key="card.index"
        :to="`/relatorios/${card.index}`"
        class="card"
      >
        <div class="card-info">
          <div class="time-date">
            <span class="time">{{ card.time }}</span>
            <span class="date">{{ card.date }}</span>
          </div>
        </div>
        <div class="divider"></div>
        <div class="card-content">
          <div class="headline">
            <span class="dot" :class="card.dotClass"></span>
            <span class="title">{{ card.title }}</span>
          </div>
          <div class="status">{{ card.statusText }}</div>
        </div>
      </NuxtLink>
    </div>
  </div>
</template>

<style scoped>
.main-content {
  min-height: calc(100vh - 40px);
  background: #f7f7fa;
  padding-top: 40px;
  box-sizing: border-box;
  width: 100%;
}

.cards-area {
  max-width: calc(100% - 128px);
  margin-left: 0;
  margin-right: 0;
  display: flex;
  flex-direction: column;
  gap: 28px;
  padding: 0 0 0 32px;
}

.card {
  width: 100%;
  background: #fff;
  border-radius: 20px;
  box-shadow: 0 2px 8px rgba(0,0,0,0.06);
  padding: 24px 32px;
  display: flex;
  align-items: center;
  gap: 32px;
  text-decoration: none;
  transition: box-shadow .2s;
}
.card:hover {
  box-shadow: 0 4px 18px rgba(0,0,0,0.10);
}
.card-info { display: flex; flex-direction: column; justify-content: center; min-width: 92px; }
.time-date { display: flex; flex-direction: column; gap: 6px; text-align: left; }
.time { font-family: 'SourceCodePro-SemiBold', monospace; font-size: 15px; color: #222; font-weight: 600; }
.date { font-family: 'SourceCodePro-Regular', monospace; font-size: 13px; color: #888; }
.divider { width: 2px; height: 46px; background: #eeeeee; border-radius: 2px; margin-right: 24px; }
.card-content { display: flex; flex-direction: column; gap: 7px; }
.headline { display: flex; align-items: center; gap: 8px; }
.dot { width: 17px; height: 17px; border-radius: 50%; display: inline-block; }
.dot-yellow { background: #ffe969; }
.dot-red { background: #ff6e6e; }
.dot-green { background: #85ff58; }
.title { font-family: 'SourceCodePro-Medium', monospace; font-size: 16.5px; font-weight: 500; color: #222; }
.status { font-family: 'SourceCodePro-Regular', monospace; font-size: 15px; color: #444; }
</style>