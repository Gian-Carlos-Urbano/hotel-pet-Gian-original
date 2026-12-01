<script setup>
import { computed, onMounted, ref } from 'vue';
import { RouterLink, useRoute } from 'vue-router';

const API_URL = 'http://localhost:3000';
const route = useRoute();
const fornecedores = ref([]);
const termoBusca = ref('');
const mensagem = ref('');
const erro = ref('');
const fornecedorExclusao = ref(null);

async function carregarFornecedores() {
  erro.value = '';

  try {
    const resposta = await fetch(`${API_URL}/fornecedores`);

    if (!resposta.ok) {
      throw new Error();
    }

    fornecedores.value = await resposta.json();
  } catch {
    erro.value = 'Não foi possível carregar os fornecedores.';
  }
}

const fornecedoresFiltrados = computed(() => {
  const texto = termoBusca.value.trim().toLowerCase();

  if (!texto) {
    return fornecedores.value;
  }

  return fornecedores.value.filter((fornecedor) =>
    [fornecedor.nome, fornecedor.razaoSocial, fornecedor.documento, fornecedor.telefone, fornecedor.tipoServico]
      .some((valor) => String(valor || '').toLowerCase().includes(texto)),
  );
});

async function excluirFornecedor(fornecedor) {
  fornecedorExclusao.value = fornecedor;
}

function cancelarExclusao() {
  fornecedorExclusao.value = null;
}

async function confirmarExclusao() {
  const fornecedor = fornecedorExclusao.value;

  if (!fornecedor) {
    return;
  }

  mensagem.value = '';
  erro.value = '';

  try {
    const resposta = await fetch(`${API_URL}/fornecedores/${fornecedor.id}`, {
      method: 'DELETE',
    });

    if (!resposta.ok) {
      throw new Error();
    }

    await carregarFornecedores();
    mensagem.value = 'Fornecedor excluído com sucesso!';
  } catch {
    erro.value = 'Não foi possível excluir o fornecedor.';
  } finally {
    fornecedorExclusao.value = null;
  }
}

onMounted(() => {
  mensagem.value = String(route.query.mensagem || '');
  carregarFornecedores();
});
</script>

<template>
  <div class="page-shell">
    <header class="page-header">
      <div>
        <h1>Listagem de Fornecedores</h1>
        <p>Consulte os fornecedores cadastrados para o hotel PetSchool.</p>
      </div>

      <RouterLink class="btn btn-primary add-btn" :to="{ name: 'addFornecedor' }">
        + Cadastrar Fornecedor
      </RouterLink>
    </header>

    <div v-if="mensagem" class="alert alert-success" role="status">{{ mensagem }}</div>
    <div v-if="erro" class="alert alert-danger" role="alert">{{ erro }}</div>

    <div class="search-box">
      <span class="search-icon">⌕</span>
      <input v-model="termoBusca" type="text" placeholder="Pesquisar fornecedor" />
    </div>

    <div class="table-wrap">
      <table class="table table-hover align-middle">
        <thead>
          <tr>
            <th>Nome</th>
            <th>Razão Social</th>
            <th>CPF ou CNPJ</th>
            <th>Telefone</th>
            <th>Tipo de Serviço</th>
            <th>Ações</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="fornecedor in fornecedoresFiltrados" :key="fornecedor.id">
            <td>{{ fornecedor.nome }}</td>
            <td>{{ fornecedor.razaoSocial }}</td>
            <td>{{ fornecedor.documento }}</td>
            <td>{{ fornecedor.telefone }}</td>
            <td>{{ fornecedor.tipoServico }}</td>
            <td>
              <div class="action-group">
                <RouterLink
                  class="btn btn-sm btn-outline-primary action-btn"
                  :to="`/fornecedores/${fornecedor.id}/editar`"
                >
                  Editar
                </RouterLink>
                <button
                  class="btn btn-sm btn-outline-danger action-btn danger-btn"
                  @click="excluirFornecedor(fornecedor)"
                >
                  Excluir
                </button>
              </div>
            </td>
          </tr>
          <tr v-if="fornecedoresFiltrados.length === 0">
            <td colspan="6" class="text-center text-body-secondary py-4">
              Nenhum fornecedor encontrado.
            </td>
          </tr>
        </tbody>
      </table>
    </div>

    <div class="footer-text">Exibindo {{ fornecedoresFiltrados.length }} fornecedores</div>

    <div v-if="fornecedorExclusao" class="modal-backdrop-custom" role="presentation">
      <section class="delete-modal" role="dialog" aria-modal="true" aria-labelledby="deleteModalTitle">
        <h2 id="deleteModalTitle">Excluir fornecedor</h2>
        <div class="modal-divider"></div>

        <p class="modal-question">
          Deseja realmente excluir o fornecedor
          <strong>{{ fornecedorExclusao.razaoSocial || fornecedorExclusao.nome }}?</strong>
        </p>
        <p class="modal-warning">Esta ação removerá o registro da API.</p>

        <div class="modal-actions">
          <button type="button" class="btn modal-cancel" @click="cancelarExclusao">
            Cancelar
          </button>
          <button type="button" class="btn modal-confirm" @click="confirmarExclusao">
            Confirmar exclusão
          </button>
        </div>
      </section>
    </div>
  </div>
</template>

<style scoped>
.page-shell { width: 100%; }
.page-header { display: flex; align-items: flex-start; justify-content: space-between; gap: 1rem; margin-bottom: 1.5rem; }
.page-header h1 { margin: 0; font-size: clamp(2.2rem, 3vw, 3rem); font-weight: 800; color: #1d2733; }
.page-header p { margin: 0.4rem 0 0; color: #5f6b7a; font-size: 1.1rem; }
.add-btn { min-width: 190px; min-height: 48px; border-radius: 8px; font-weight: 700; font-size: 1.05rem; }
.search-box { display: flex; align-items: center; gap: 0.75rem; width: 100%; background: #fff; border: 1px solid #dfe4ea; border-radius: 10px; padding: 0.9rem 1rem; margin-bottom: 1.3rem; }
.search-icon { font-size: 1.5rem; color: #6c757d; line-height: 1; }
.search-box input { width: 100%; border: none; outline: none; font-size: 1.05rem; color: #212529; background: transparent; }
.table-wrap { width: 100%; overflow-x: auto; background: #fff; border: 1px solid #dde3ea; border-radius: 10px; }
.table { margin: 0; min-width: 980px; }
.table thead th { background: #edf0f3; color: #1e2a37; font-weight: 700; border-bottom: 1px solid #dde3ea; padding: 0.9rem 0.8rem; }
.table tbody td { padding: 0.9rem 0.8rem; vertical-align: middle; color: #1f2937; }
.action-group { display: flex; gap: 0.6rem; align-items: center; }
.action-btn { min-width: 78px; border-radius: 7px; font-weight: 600; }
.danger-btn { border-color: #dc3545; color: #dc3545; }
.footer-text { margin-top: 1rem; color: #5f6b7a; }
.modal-backdrop-custom {
  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, 0.24);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1050;
}
.delete-modal {
  width: 480px;
  max-width: calc(100vw - 32px);
  background: #fff;
  border-radius: 10px;
  box-shadow: 0 4px 18px rgba(0, 0, 0, 0.18);
  padding: 28px 28px 24px;
  color: #2f2f2f;
}
.delete-modal h2 {
  margin: 0;
  font-size: 22px;
  line-height: 1.25;
  font-weight: 700;
  color: #252525;
}
.modal-divider {
  height: 1px;
  background: #d8d8d8;
  margin: 14px 0 22px;
}
.modal-question {
  margin: 0 0 18px;
  color: #555;
  font-size: 15px;
  line-height: 1.45;
}
.modal-question strong {
  display: block;
  color: #555;
  font-weight: 700;
}
.modal-warning {
  margin: 0 0 22px;
  color: #858585;
  font-size: 12px;
  line-height: 1.3;
}
.modal-actions {
  display: flex;
  justify-content: flex-end;
  gap: 10px;
}
.modal-actions .btn {
  height: 44px;
  border-radius: 6px;
  border: 0;
  padding: 0 16px;
  font-size: 13px;
  line-height: 1.05;
  font-weight: 700;
  white-space: normal;
}
.modal-cancel {
  min-width: 110px;
  background: #7d7d7d;
  color: #fff;
}
.modal-confirm {
  min-width: 150px;
  background: #c84b55;
  color: #fff;
}
.modal-cancel:hover,
.modal-cancel:focus {
  background: #707070;
  color: #fff;
}
.modal-confirm:hover,
.modal-confirm:focus {
  background: #b83f49;
  color: #fff;
}
@media (max-width: 768px) { .page-header { flex-direction: column; } .add-btn { width: 100%; } }
</style>
