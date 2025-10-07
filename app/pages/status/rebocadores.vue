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

const rebocadores = computed(() => {
  const map = {}
  for (const rel of relatorios) {
    const rebocador = rel.nomeRebocador || '—'
    if (!map[rebocador]) map[rebocador] = []
    map[rebocador].push(rel)
  }
  return map
})

const getRebocadorStatus = (operacoes=[]) => {
  const allStatus = operacoes.map(r => (r.statusRebocador || '').toLowerCase())
  if (allStatus.some(s => ['cancelado', 'cancelada'].includes(s))) 
    return { text: 'Cancelado', color: 'dot-red' }
  if (allStatus.some(s => ['pendente', 'aguardando', 'atrasado'].includes(s))) 
    return { text: 'Pendente', color: 'dot-yellow' }
  if (allStatus.some(s => ['executado', 'realizada', 'realizada com atraso'].includes(s))) 
    return { text: 'Concluído', color: 'dot-green' }
  return { text: 'Desconhecido', color: 'dot-yellow' }
}

const formatDateTime = (str) => {
  if (!str) return '—'
  const dt = new Date(str)
  return dt.toLocaleDateString('pt-BR', { timeZone: 'America/Sao_Paulo' }) + ' ' + dt.toLocaleTimeString('pt-BR', { hour:'2-digit', minute:'2-digit', timeZone:'America/Sao_Paulo' })
}
</script>

<template>
  <div class="main-content">
    <div class="table-area">
      <div class="table-title">Status dos Rebocadores</div>
      <table class="ships-table">
        <thead>
          <tr>
            <th>Rebocador</th>
            <th>Status Geral</th>
            <th>Última Janela Solicitada</th>
            <th>Navio</th>
            <th>Tipo de Movimento</th>
            <th>Equipe Responsável</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="(ops, rebocador) in rebocadores" :key="rebocador">
            <td>{{ rebocador }}</td>
            <td>
              <span class="dot" :class="getRebocadorStatus(ops).color"></span>
              <span class="status-text">{{ getRebocadorStatus(ops).text }}</span>
            </td>
            <td>
              <span v-if="ops.length">{{ formatDateTime(ops.slice(-1)[0].janelaSolicitada) }}</span>
              <span v-else>—</span>
            </td>
            <td>
              {{ ops.slice(-1)[0]?.identificadorNavio?.comum || '—' }}
            </td>
            <td>
              {{ ops.slice(-1)[0]?.tipoMovimentacao || '—' }}
            </td>
            <td>
              {{ ops.slice(-1)[0]?.equipeResponsavel || '—' }}
            </td>
          </tr>
        </tbody>
      </table>
    </div>
  </div>
</template>

<style scoped>
.main-content {
  min-height: 98vh;
  background: #f7f7fa;
  padding-left: 128px;
  padding-top: 36px;
  box-sizing: border-box;
}
.table-area {
  background: #fff;
  border-radius: 20px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.06);
  max-width: 1200px;
  width: 100%;
  padding: 24px 32px;
}
.table-title {
  font-family: 'SourceCodePro-Medium', monospace;
  font-weight: 500;
  font-size: 20px;
  color: #222;
  margin-bottom: 20px;
  border-bottom: 2px solid #eeeeee;
  padding-bottom: 12px;
}
.ships-table {
  width: 100%;
  border-collapse: separate;
  border-spacing: 0 10px;
  font-family: 'SourceCodePro-Regular', monospace;
  font-size: 14px;
  color: #222;
}
.ships-table th {
  background: #fafafa;
  color: #444;
  font-size: 14px;
  font-weight: 600;
  padding: 12px 10px;
  border-bottom: 1px solid #eeeeee;
  text-align: left;
}
.ships-table th:first-child {
  border-radius: 12px 0 0 12px;
}
.ships-table th:last-child {
  border-radius: 0 12px 12px 0;
}
.ships-table td {
  padding: 14px 10px;
  background: #fff;
  border-bottom: 1px solid #f0f0f0;
  font-size: 14px;
  vertical-align: middle;
}
.dot {
  width: 17px;
  height: 17px;
  border-radius: 50%;
  display: inline-block;
  margin-right: 8px;
}
.dot-yellow { background: #ffe969; }
.dot-red { background: #ff6e6e; }
.dot-green { background: #85ff58; }
.status-text {
  font-weight: 600;
  color: #444;
  vertical-align: middle;
  white-space: nowrap;
}
@media (max-width: 1100px) {
  .table-area { max-width: 100vw; padding: 8px 4vw; }
  .ships-table th, .ships-table td { font-size: 13px; padding: 6px 3px;}
}
</style>
