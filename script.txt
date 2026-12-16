{
  // Tarjetas del taller: una por tema. La que lleva "mia: true" es la tarjeta personalizada.
  const semanas = [
    {
      num: 'Semana 1',
      titulo: 'Prompts que funcionan',
      texto: 'Aprendí a pedirle cosas claras a Claude, con contexto y un resultado concreto. Mi práctica fue una cafetería en Antigua Guatemala.'
    },
    {
      num: 'Semana 2',
      titulo: 'Mi primera página web',
      texto: 'HTML para la estructura, CSS para el diseño y JavaScript para que la página responda al hacer clic.'
    },
    {
      num: 'Mi proyecto',
      titulo: 'Claude en mi trabajo de arquitectura',
      texto: 'Quiero usar Claude junto a Revit y AutoCAD para revisar modelos, ordenar planos y ahorrar horas en cada proyecto.',
      mia: true
    },
    {
      num: 'Lo que sigue',
      titulo: 'Subir mi trabajo a GitHub',
      texto: 'Guardar los tres archivos en un commit y verlos en línea después de hacer git push.'
    }
  ];

  const preguntas = [
    {
      p: '¿Necesito saber programar para tomar el taller?',
      r: 'No. Claude escribe el código a partir de tus instrucciones, y en el taller aprendes a leerlo y cambiarlo.'
    },
    {
      p: '¿Qué archivos tiene esta página?',
      r: 'Tres: index.html con el contenido, styles.css con el diseño y script.js con la interacción de este botón.'
    },
    {
      p: '¿Cómo veo la página en mi computadora?',
      r: 'Abre index.html con doble clic y se muestra en tu navegador. No hace falta instalar nada.'
    },
    {
      p: '¿Cuándo son las clases?',
      r: 'Los martes a las 6:30 PM, hora de Guatemala.'
    }
  ];

  const esc = (t) => String(t).replace(/[&<>"']/g, (c) => ({ '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;' }[c]));

  const tarjetas = document.getElementById('tarjetas');
  tarjetas.innerHTML = semanas.map((s) => `
    <article class="tarjeta${s.mia ? ' mia' : ''}">
      <p class="num">${esc(s.num)}</p>
      <h3>${esc(s.titulo)}</h3>
      <p>${esc(s.texto)}</p>
    </article>`).join('');

  const lista = document.getElementById('listaFaq');
  lista.innerHTML = preguntas.map((q) => `
    <div class="pregunta">
      <h3>${esc(q.p)}</h3>
      <p>${esc(q.r)}</p>
    </div>`).join('');

  // Botón que muestra y oculta las preguntas frecuentes
  const boton = document.getElementById('btnFaq');
  boton.addEventListener('click', () => {
    const abierto = boton.getAttribute('aria-expanded') === 'true';
    boton.setAttribute('aria-expanded', String(!abierto));
    lista.hidden = abierto;
    boton.textContent = abierto ? 'Mostrar preguntas frecuentes' : 'Ocultar preguntas frecuentes';
  });
}
