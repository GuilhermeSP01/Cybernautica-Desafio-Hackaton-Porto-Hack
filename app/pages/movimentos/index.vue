<script setup>
const shipMovements = [
  {
    id: 'MSC-SANTOS-001',
    terminal: 'Tecon Santos',
    operation: 'descarga',
    planning: '2025-09-01 08:00',
    real: '2025-09-01 08:10',
    eta: '2025-09-01 08:00',
    etb: '2025-09-03 22:00',
    status: 'Saindo',
    statusType: 'success',
    impediment: true,
    impedimentDesc: 'Inconsistência entre registros: terminal indica atracação concluída em 2025-09-01T08:10:00, enquanto registros de prático e amarração mostram operações em 2025-09-02 (dataSolicitacao 2025-09-02T07:00:00 e dataExecucao 2025-09-02T07:45:00). Essa diferença indica atraso/rescheduling ou falha de sincronização de informações, risco de alocação incorreta de recursos e falhas de planejamento operacional no terminal.'
  },
  {
    id: 'MAERSK-VITORIA-002',
    terminal: 'Brasil Terminal Portuário',
    operation: 'carga',
    planning: '2025-09-01 09:00',
    real: '2025-09-01 09:05',
    eta: '2025-09-01 12:00',
    etb: '2025-09-04 01:00',
    status: 'Saindo',
    statusType: 'success',
    impediment: false,
    impedimentDesc: ''
  },
  {
    id: 'COSCO-BR-003',
    terminal: 'Ecoporto Santos',
    operation: 'descarga',
    planning: '2025-09-01 10:00',
    real: '2025-09-01 10:10',
    eta: '2025-09-01 15:00',
    etb: '2025-09-05 10:00',
    status: 'Saindo',
    statusType: 'success',
    impediment: true,
    impedimentDesc: '1) Atraso do rebocador (prevista 07:30 -> real 09:15) por condições meteorológicas adversas, risco para segurança e janela de manobra. 2) Inconsistência entre o registro do terminal (atracação em 2025-09-01T10:00:00) e os registros operacionais (praticagem e amarração em 2025-09-03), indicando possível remarcação ou falha de sincronização de dados que pode causar alocação incorreta de recursos e falhas no planejamento.'
  },
  {
    id: 'LOG-IN-RIO-004',
    terminal: 'Tecon Santos',
    operation: 'embarque',
    planning: '2025-09-01 11:30',
    real: '2025-09-01 11:40',
    eta: '2025-09-01 18:00',
    etb: '2025-09-03 18:00',
    status: 'Saindo',
    statusType: 'success',
    impediment: false,
    impedimentDesc: ''
  },
  {
    id: 'HAMBURG-SANTOS-005',
    terminal: 'Brasil Terminal Portuário',
    operation: 'descarga',
    planning: '2025-09-01 12:30',
    real: '2025-09-01 12:35',
    eta: '2025-09-01 09:00',
    etb: '2025-09-06 03:00',
    status: 'Saindo',
    statusType: 'success',
    impediment: true,
    impedimentDesc: 'Falha hidráulica no rebocador \'Rebocador Litoral V\' (NAV123460) resultou em cancelamento da manobra. Embora HAMBURG-SANTOS-005 tenha executado praticagem e amarração com sucesso, a indisponibilidade do rebocador reduz a capacidade de atendimento de manobras subsequentes no terminal, representando risco de atrasos ou necessidade de realocação de recursos para próximas operações.'
  },
  {
    id: 'MSC-DELAY-006',
    terminal: 'Ecoporto Santos',
    operation: 'descarga',
    planning: '2025-09-01 13:00',
    real: '',
    eta: '2025-09-01 14:00',
    etb: '2025-09-04 20:00',
    status: 'Aguardando',
    statusType: 'warning',
    impediment: true,
    impedimentDesc: 'Névoa densa impediu a praticagem (motivo: "Névoa densa impediu aproximação"), resultando em manobra pendente; amarração também está aguardando liberação de berço. Risco: atraso na atracação e impacto na alocação de berço e recursos do terminal.'
  },
  {
    id: 'MAERSK-CANCEL-007',
    terminal: 'Tecon Santos',
    operation: 'embarque',
    planning: '2025-09-01 14:00',
    real: '',
    eta: '',
    etb: '',
    status: 'Cancelado',
    statusType: 'error',
    impediment: true,
    impedimentDesc: 'Saída cancelada por problema técnico no leme (informado em praticagem) e embarcação retida por ordem da Capitania (amarradores). Navio não realizou manobra de saída, o que impede a operação e impacta a disponibilidade de berço e recursos do terminal até resolução e manutenção.'
  },
  {
    id: 'COSCO-AGUARDANDO-008',
    terminal: 'Brasil Terminal Portuário',
    operation: 'descarga',
    planning: '2025-09-01 15:00',
    real: '',
    eta: '2025-09-03 17:00',
    etb: '2025-09-06 12:00',
    status: 'Aguardando',
    statusType: 'warning',
    impediment: true,
    impedimentDesc: 'Janela de atracação ocupada (praticagem pendente e manobra reagendada) e rebocador atrasado por espera de desocupação do berço, além de amarração ainda pendente. Adicionalmente, terminal indica que o manifesto ainda não foi aprovado pela Receita (aguardando documentação). Esses fatores podem causar atraso na atracação, ocupação prolongada de berço e necessidade de realocação de recursos no terminal.'
  },
  {
    id: 'LOG-IN-RETARDO-009',
    terminal: 'Ecoporto Santos',
    operation: 'carga',
    planning: '',
    real: '',
    eta: '',
    etb: '',
    status: 'Saindo',
    statusType: 'success',
    impediment: true,
    impedimentDesc: 'Manobra de saída realizou-se com atraso de 2h15 devido a maré desfavorável (praticagem) e houve inspeção extra pela Receita Federal que atrasou a desamarração; esses fatores prolongaram a ocupação do berço e podem causar atrasos na programação do terminal.'
  },
  {
    id: 'HAMBURG-EMERGENCIA-010',
    terminal: 'Tecon Santos',
    operation: 'embarque',
    planning: '2025-09-01 08:00',
    real: '2025-09-01 08:06',
    eta: '',
    etb: '',
    status: 'Aguardando',
    statusType: 'warning',
    impediment: true,
    impedimentDesc: 'Chegada em caráter emergencial por desvio médico e registro de interrupção por problema mecânico (\'Operação interrompida por problemas mecânicos no navio\' no terminal); amarração efetuada em caráter emergencial com reforço de segurança. Além disso, rebocador \'Rebocador Impacto\' sofreu colisão em pilar e teve operação suspensa, reduzindo disponibilidade de rebocadores. Esses fatores elevam o risco de atraso na conclusão da operação e impacto na disponibilidade do berço.'
  }
]
</script>

<template>
  <div class="main-content">
    <div class="table-area">
      <div class="table-title">Resumo dos Movimentos de Navios no Porto</div>
      <table class="ships-table">
        <thead>
          <tr>
            <th>ID do Navio</th>
            <th>Terminal</th>
            <th>Operação</th>
            <th>Data/Hora de Atracação Planejada</th>
            <th>Data/Hora de Atracação Real</th>
            <th>Hora Estimada de Chegada (ETA)</th>
            <th>Hora Estimada de Atracação (ETB)</th>
            <th>Status Atual</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="item in shipMovements" :key="item.id">
            <td>{{ item.id }}</td>
            <td>{{ item.terminal }}</td>
            <td>{{ item.operation }}</td>
            <td>{{ item.planning || '—' }}</td>
            <td>{{ item.real || '—' }}</td>
            <td>{{ item.eta || '—' }}</td>
            <td>{{ item.etb || '—' }}</td>
            <td>
              <div class="status-container">
                <span
                  :class="[
                    'status-indicator',
                    item.statusType === 'success' ? 'status-success' : '',
                    item.statusType === 'warning' ? 'status-warning' : '',
                    item.statusType === 'error' ? 'status-error' : ''
                  ]"
                ></span>
                <span
                  :class="[
                    'status-label',
                    item.statusType === 'success' ? 'label-success' : '',
                    item.statusType === 'warning' ? 'label-warning' : '',
                    item.statusType === 'error' ? 'label-error' : ''
                  ]"
                >
                  {{ item.status }}
                </span>
                <span
                  v-if="item.impediment"
                  class="impediment-exclamation"
                  :data-tooltip="item.impedimentDesc"
                  aria-label="Possível impedimento identificado"
                >
                  ⚠️
                </span>
              </div>
            </td>
          </tr>
        </tbody>
      </table>
    </div>
  </div>
</template>

<style scoped>
body {
  background: #f7f7fa;
  min-height: 100vh;
}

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
  max-width: 1300px;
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
  overflow: visible !important;
  position: relative;
}

.ships-table td {
  padding: 14px 10px;
  background: #fff;
  border-bottom: 1px solid #f0f0f0;
  font-size: 14px;
  vertical-align: middle;
}

.status-indicator {
  width: 17px;
  height: 17px;
  border-radius: 50%;
  display: inline-block;
  vertical-align: middle;
  margin-right: 10px;
  box-shadow: 0 0 3px rgba(0,0,0,0.1);
}

.status-container {
  display: inline-flex;
  align-items: center;
  gap: 6px;
}

.status-success {
  background: #85ff58;
}

.status-warning {
  background: #ffe969;
  border: 1.5px solid #e8cd38;
}

.status-error {
  background: #ff6e6e;
  border: 1.5px solid #d82222;
}

.status-label {
  min-width: 90px;
  white-space: nowrap;
  font-weight: 600;
  font-size: 14px;
  vertical-align: middle;
  letter-spacing: 0.02em;
  color: #444;
}

.ships-table td:last-child {
  white-space: nowrap;
  min-width: 120px;
  text-overflow: ellipsis;
}

.impediment-exclamation {
  position: relative;
  color: #d82222;
  font-weight: bold;
  cursor: help;
  user-select: none;
  vertical-align: middle;
  width: 17px;
  height: 17px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.impediment-exclamation:hover::after {
  content: attr(data-tooltip);
  position: absolute;
  bottom: 125%;
  left: 50%;
  transform: translateX(-50%);
  white-space: normal;
  width: 420px;
  background-color: #333;
  color: #fff;
  padding: 8px 10px;
  border-radius: 6px;
  font-size: 13px;
  line-height: 1.3;
  box-shadow: 0 2px 8px rgba(0,0,0,0.3);
  opacity: 1;
  pointer-events: none;
  transition: opacity 0.2s ease-in-out;
  max-width: 280px;
  z-index: 9999;
  word-wrap: break-word;
}

.impediment-exclamation:hover::before {
  content: '';
  position: absolute;
  bottom: 115%;
  left: 50%;
  transform: translateX(-50%);
  border-width: 6px;
  border-style: solid;
  border-color: #333 transparent transparent transparent;
  z-index: 11;
}

.impediment-exclamation::after,
.impediment-exclamation::before {
  opacity: 0;
  pointer-events: none;
}

.impediment-exclamation:hover::after,
.impediment-exclamation:hover::before {
  opacity: 1;
}

@media (max-width: 1100px) {
  .table-area {
    max-width: 100vw;
    padding: 8px 4vw;
  }
  .ships-table th,
  .ships-table td {
    font-size: 13px;
    padding: 6px 3px;
  }
}
</style>
