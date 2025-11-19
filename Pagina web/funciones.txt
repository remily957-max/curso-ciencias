// ==== CAMBIO ENTRE SECCIONES ====
const enlaces = document.querySelectorAll('.nav-link');
const secciones = document.querySelectorAll('section');

enlaces.forEach(link => {
    link.addEventListener('click', e => {
        e.preventDefault();
        const destino = link.dataset.seccion;

        secciones.forEach(sec => sec.classList.remove('activo'));
        document.getElementById(destino).classList.add('activo');
    });
});

// ==== ACTIVIDADES SIMPLES POR UNIDAD ====
const botones = document.querySelectorAll('.boton-actividad');
const divActividad = document.getElementById('actividad');
const pregunta = document.getElementById('pregunta');
const opcionesDiv = document.getElementById('opciones');
const cerrarBtn = document.getElementById('cerrar');

const actividades = {
    1: {
        pregunta: "¿Cuál de estos animales puede volar?",
        opciones: ["Perro", "Pájaro", "Elefante"],
        correcta: 1
    },
    2: {
        pregunta: "¿Qué necesitan las plantas para crecer?",
        opciones: ["Sol, agua y tierra", "Carne y leche", "Juguetes"],
        correcta: 0
    },
    3: {
        pregunta: "¿En qué estado se encuentra el agua en un río?",
        opciones: ["Líquido", "Sólido", "Gas"],
        correcta: 0
    }
};

// Mostrar actividad al hacer clic
botones.forEach(boton => {
    boton.addEventListener('click', () => {
        const unidad = boton.dataset.unidad;
        mostrarActividad(unidad);
    });
});

function mostrarActividad(unidad) {
    const act = actividades[unidad];
    pregunta.textContent = act.pregunta;
    opcionesDiv.innerHTML = "";

    act.opciones.forEach((opcion, i) => {
        const btn = document.createElement('button');
        btn.textContent = opcion;
        btn.addEventListener('click', () => {
            if (i === act.correcta) {
                alert("¡Correcto! 🎉");
            } else {
                alert("Intenta otra vez. ❌");
            }
        });
        opcionesDiv.appendChild(btn);
    });

    divActividad.classList.remove('oculto');
}

// Cerrar actividad
cerrarBtn.addEventListener('click', () => {
    divActividad.classList.add('oculto');
});