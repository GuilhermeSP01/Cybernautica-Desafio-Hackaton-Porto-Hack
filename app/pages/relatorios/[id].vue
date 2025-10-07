<script setup>
const shipMovements = [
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

const route = useRoute()
const currentId = route.params.id

const currentShip = computed(() => {
  const idNum = parseInt(currentId)
  if (!isNaN(idNum)) {
    return shipMovements[idNum] || null
  }
  return shipMovements.find(ship => ship.identificadorNavio.comum === currentId) || null
})

const formattedDate = computed(() => {
  if (!currentShip.value?.janelaSolicitada) return '—'
  const date = new Date(currentShip.value.janelaSolicitada)
  return date.toLocaleDateString('pt-BR', { timeZone: 'America/Sao_Paulo' })
})

const formatTime = (timeStr) => {
  if (!timeStr) return '—'
  const [hours, minutes] = timeStr.split(':')
  return `${hours}:${minutes}`
}

const statusDot = (status) => {
  const s = (status || '').toLowerCase()
  if (['executado', 'realizada', 'amarrado', 'desamarrado'].includes(s)) return 'dot-green'
  if (['atrasado', 'pendente', 'aguardando'].includes(s)) return 'dot-yellow'
  if (['cancelado', 'cancelada'].includes(s)) return 'dot-red'
  return 'dot-yellow'
}


</script>

<template>
  <div v-if="currentShip" class="page-container">
    <div class="ship-header">
      <div 
        class="ship-avatar" 
        :class="statusDot(currentShip.statusFinal)"
      ></div>
      <div class="ship-title-block">
        <div class="ship-name">{{ currentShip.identificadorNavio.comum }}</div>
        <ul class="ship-details">
          <li>Rebocador: {{ currentShip.nomeRebocador }}</li>
          <li>Tipo de Movimento: {{ currentShip.tipoMovimentacao }}</li>
          <li>Local de Atracação: {{ currentShip.localAmarracao }}</li>
          <li>Equipe Responsável: {{ currentShip.equipeResponsavel }}</li>
        </ul>
      </div>
    </div>

    <div class="content-flex">
      <div class="status-area card">
        <div class="section-title">Status</div>
        <div class="status-list">
          <div class="status-item">
            <span class="dot" :class="statusDot(currentShip.statusRebocador)"></span>
            <span class="name">Rebocador</span>
            <span class="desc">{{ currentShip.statusRebocador || '—' }}</span>
          </div>
          <div class="status-item">
            <span class="dot" :class="statusDot(currentShip.statusPraticagem)"></span>
            <span class="name">Praticagem</span>
            <span class="desc">{{ currentShip.statusPraticagem || '—' }}</span>
          </div>
          <div class="status-item">
            <span class="dot" :class="statusDot(currentShip.statusAmarracao)"></span>
            <span class="name">Amarração</span>
            <span class="desc">{{ currentShip.statusAmarracao || '—' }}</span>
          </div>
          <div class="status-item">
            <span class="dot" :class="statusDot(currentShip.statusFinal)"></span>
            <span class="name">Status Final</span>
            <span class="desc">{{ currentShip.statusFinal || '—' }}</span>
          </div>
        </div>
      </div>

      <div class="agenda-area card">
        <div class="section-title">Agenda</div>
        <div class="agenda-list">
          <div class="agenda-item">
            <span class="name">Solicitação</span>
            <span class="date">{{ formattedDate }}</span>
            <span class="time">{{ formatTime(currentShip.horaPrevistaRebocador) }}</span>
          </div>
          <div class="agenda-item">
            <span class="name">Programação Rebocador</span>
            <span class="time">{{ formatTime(currentShip.horaPrevistaRebocador) }}</span>
          </div>
          <div class="agenda-item">
            <span class="name">Execução Rebocador</span>
            <span class="time">{{ formatTime(currentShip.horaRealRebocador) }}</span>
          </div>
        </div>
      </div>
    </div>

    <div class="info-block">
      <div class="info-section">
        <div class="info-title">Observações Gerais</div>
        <div class="info-text">
          {{ currentShip.observacoesGerais }}
        </div>
      </div>
      <div class="info-section">
        <div class="info-title">Solução Proposta</div>
        <div class="info-text">
          {{ currentShip.solucao }}
        </div>
      </div>
    </div>
  </div>

  <div v-else class="page-container">
    <p>Navio não encontrado. Verifique o ID da rota.</p>
  </div>
</template>

<style scoped>
.page-container {
  max-width: 1300px;
  margin: 0 auto;
  padding: 32px 16px;
}

.ship-header {
  display: flex;
  gap: 16px;
  align-items: flex-start;
  margin-bottom: 18px;
}

.ship-avatar {
  width: 50px;
  height: 50px;
  border-radius: 100%;
  background: #eee;
  margin-top: 6px;
}
.ship-title-block {
  flex: 1;
}
.ship-name {
  font-family: "SourceCodePro-SemiBold", monospace;
  font-size: 18px;
  margin-bottom: 6px;
  color: #222;
}

.ship-details {
  padding-left: 16px;
  color: #222;
  font-family: "SourceCodePro-Regular", monospace;
  font-size: 14px;
}

.content-flex {
  display: flex;
  gap: 24px;
  margin-bottom: 20px;
}

.card {
  background: #fff;
  border-radius: 16px;
  box-shadow: 0 2px 8px rgba(0,0,0,0.05);
  padding: 22px 34px;
  flex: 1;
  min-width: 230px;
}

.section-title {
  font-family: "Inter-Medium", sans-serif;
  font-size: 18px;
  margin-bottom: 10px;
  color: #222;
  font-weight: 600;
}

.status-list {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.status-item {
  display: flex;
  align-items: center;
  gap: 9px;
  font-family: "SourceCodePro-Regular", monospace;
  font-size: 15px;
}
.status-item .name {
  min-width: 90px;
}
.dot {
  width: 18px;
  height: 18px;
  border-radius: 50%;
  display: inline-block;
}
.dot-green { background: #85ff58; }
.dot-yellow { background: #ffe969; }
.dot-red { background: #ff6e6e; }

.agenda-list {
  display: flex;
  flex-direction: column;
  gap: 10px;
  font-family: "SourceCodePro-Regular", monospace;
  font-size: 15px;
}
.agenda-item {
  display: flex;
  gap: 18px;
  align-items: center;
}
.agenda-item .date { font-size: 14px; color: #aaa; }
.agenda-item .time { font-size: 14px; color: #093283; font-weight: 600; }

.info-block {
  margin-top: 26px;
  display: flex;
  gap: 28px;
}

.info-section {
  flex: 1;
  background: #fff;
  border-radius: 12px;
  box-shadow: 0 2px 8px rgba(0,0,0,0.04);
  padding: 18px 24px;
  font-family: "SourceCodePro-Regular", monospace;
  margin-bottom: 0;
  display: flex;
  flex-direction: column;
  gap: 7px;
}

.info-title {
  font-family: "SourceCodePro-SemiBold", monospace;
  font-size: 15px;
  background: #222;
  color: #fff;
  border-radius: 3px;
  padding: 6px 15px 6px 9px;
  margin-bottom: 6px;
  width: fit-content;
  font-weight: 500;
  letter-spacing: 0.5px;
}

.info-text {
  font-size: 14px;
  line-height: 1.5;
  color: #353535;
}

@media (max-width: 900px) {
  .content-flex { flex-direction: column; gap: 14px; }
  .info-block { flex-direction: column; gap: 14px; }
  .card { min-width: unset; }
}
</style>
