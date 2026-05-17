<script>
  import { onMount } from 'svelte';
 
  let nuevaTarea = $state('');
  let tareasPendientes = $state([]);
  let tareasCompletadas = $state([]);
 
  let draggedItem = null;
  let draggedFrom = null;
 
  onMount(() => {
    const tareas = localStorage.getItem('tareas');
    const tareasComp = localStorage.getItem('tareasCompletadas');
    if (tareas) tareasPendientes = JSON.parse(tareas);
    if (tareasComp) tareasCompletadas = JSON.parse(tareasComp);
  });
 
  $effect(() => {
    localStorage.setItem('tareas', JSON.stringify(tareasPendientes));
    localStorage.setItem('tareasCompletadas', JSON.stringify(tareasCompletadas));
  });
 
  function agregarTarea() {
    if (nuevaTarea.trim() === '') return;
    tareasPendientes = [...tareasPendientes, { id: Date.now(), texto: nuevaTarea.trim() }];
    nuevaTarea = '';
  }
 
  function completarTarea(tarea) {
    tareasPendientes = tareasPendientes.filter(t => t.id !== tarea.id);
    tareasCompletadas = [...tareasCompletadas, tarea];
  }
 
  function eliminarCompletada(tarea) {
    tareasCompletadas = tareasCompletadas.filter(t => t.id !== tarea.id);
  }
 
  function onDragStart(tarea, lista) {
    draggedItem = tarea;
    draggedFrom = lista;
  }
 
  function onDragOver(e, lista, index) {
    e.preventDefault();
    if (!draggedItem || draggedFrom !== lista) return;
    const arr = lista === 'pendientes' ? tareasPendientes : tareasCompletadas;
    const fromIndex = arr.findIndex(t => t.id === draggedItem.id);
    if (fromIndex === index || fromIndex === -1) return;
    const newArr = [...arr];
    newArr.splice(fromIndex, 1);
    newArr.splice(index, 0, draggedItem);
    if (lista === 'pendientes') tareasPendientes = newArr;
    else tareasCompletadas = newArr;
  }
 
  function onDragEnd() {
    draggedItem = null;
    draggedFrom = null;
  }
</script>
 
<main>
  <div class="envoltorio">
 
    <header>
      <h1>Tareas</h1>
      <span class="contador">{tareasPendientes.length} pendientes</span>
    </header>
 
    <div class="NombreTarea">
      <input
        type="text"
        bind:value={nuevaTarea}
        placeholder="Nueva tarea..."
        onkeydown={(e) => e.key === 'Enter' && agregarTarea()}
      />
      <button onclick={agregarTarea}>Añadir</button>
    </div>
 
    <section>
      <p class="section-label">Pendientes</p>
      <div class="list">
        {#if tareasPendientes.length === 0}
          <p class="empty">Sin tareas pendientes</p>
        {/if}
        {#each tareasPendientes as tarea, i (tarea.id)}
          <div
            class="task"
            draggable="true"
            onclick={() => completarTarea(tarea)}
            ondragstart={() => onDragStart(tarea, 'pendientes')}
            ondragover={(e) => onDragOver(e, 'pendientes', i)}
            ondragend={onDragEnd}
            role="button"
            tabindex="0"
            title="Clic para completar"
          >
            {tarea.texto}
          </div>
        {/each}
      </div>
    </section>
 
    <section>
      <p class="section-label">Completadas</p>
      <div class="list">
        {#if tareasCompletadas.length === 0}
          <p class="empty">Ninguna completada aún</p>
        {/if}
        {#each tareasCompletadas as tarea, i (tarea.id)}
          <div
            class="tarea tareaCompletada"
            draggable="true"
            onclick={() => eliminarCompletada(tarea)}
            ondragstart={() => onDragStart(tarea, 'completadas')}
            ondragover={(e) => onDragOver(e, 'completadas', i)}
            ondragend={onDragEnd}
            role="button"
            tabindex="0"
            title="Clic para eliminar"
          >
            {tarea.texto}
          </div>
        {/each}
      </div>
    </section>
 
  </div>
</main>
 
<style>
  @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500&display=swap');
 
  * { box-sizing: border-box; margin: 0; padding: 0; }
 
  main {
    min-height: 100vh;
    background: #fafafa;
    display: flex;
    justify-content: center;
    padding: 4rem 1rem;
    font-family: 'Inter', sans-serif;
  }
 
  .envoltorio {
    width: 100%;
    max-width: 480px;
    display: flex;
    flex-direction: column;
    gap: 2.5rem;
  }
 
  header {
    display: flex;
    align-items: baseline;
    gap: 12px;
  }
 
  h1 {
    font-size: 1.5rem;
    font-weight: 500;
    color: #111;
    letter-spacing: -0.02em;
  }
 
  .contador {
    font-size: 0.8rem;
    color: #aaa;
  }
 
  .NombreTarea {
    display: flex;
    gap: 8px;
  }
 
  input{
    flex: 1;
    height: 42px;
    padding: 0 12px;
    border: 1px solid #e0e0e0;
    border-radius: 8px;
    font-size: 0.9rem;
    font-family: 'Inter', sans-serif;
    color: #111;
    background: #fff;
    outline: none;
    transition: border-color 0.15s;
  }
 
  input::placeholder { color: #ccc; }
  input:focus { border-color: #111; }
 
  button {
    height: 42px;
    padding: 0 18px;
    background: #111;
    color: #fff;
    border: none;
    border-radius: 8px;
    font-size: 0.875rem;
    font-family: 'Inter', sans-serif;
    font-weight: 500;
    cursor: pointer;
    transition: opacity 0.15s;
  }
 
  button:hover { opacity: 0.8; }
  button:active { opacity: 0.6; }
 
  .section-label {
    font-size: 0.75rem;
    font-weight: 500;
    color: #bbb;
    letter-spacing: 0.06em;
    text-transform: uppercase;
    margin-bottom: 8px;
  }
 
  .list {
    display: flex;
    flex-direction: column;
    gap: 4px;
  }
 
  .empty {
    font-size: 0.85rem;
    color: #ddd;
    padding: 12px 0;
  }
 
  .tarea {
    padding: 12px 14px;
    background: white;
    border: 1px solid #ebebeb;
    border-radius: 8px;
    font-size: 0.9rem;
    color: #222;
    cursor: pointer;
    user-select: none;
    transition: border-color 0.12s, background 0.12s;
  }
 
  .tarea:hover {
    border-color: #ccc;
    background: #fdfdfd;
  }
 
  .tareaCompletada {
    color:black;
    background: rgba(0, 255, 0, 0.4);
    border-color:rgba(0, 255, 0, 1);
  }
 
  .tareaCompletada:hover {
    border-color: #f87171;
    background: #fff5f5;
  }
  
</style>