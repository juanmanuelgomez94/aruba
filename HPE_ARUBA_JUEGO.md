### Procedimiento para alta en ARUBA
  
Primeramente tenemos que entender que el portal de aruba va a estar entrelazado con HPE GREEN LAKE, en donde se realizara la creación del espacio de trabajo en HPE GREEN LAKE, por lo cual se reflejara todo lo agregado en aruba. Una vez que se crea el espacio de trabajo hay que agregar la región "U WEST", cuando ya la agregamos tenemos que entrar al portal de aruba y ver que nuestro tenant este ya creado y reflejado en el mismo. Luego damos en la opciona "EDITAR" y lo agregamos al group de "metrotel", el proximo paso después de esto será ir nuevamente a HPE GREEN LAKE para asignar los dispositivos. Dentro de las asignaciones de dispositivos, primero se asigna al tenant el cual seleccionaremos, y luego se le agregara una suscripción. Cuando ya tenemos estos pasos completos volvemos al portal de aruba en donde entraremos al tenant recientemente creado para agregar un sitio. En el sitio agregaremos el nombre del Cliente y pondremos su direccion, codigo postal y Latitud, longitud. Ya estaria. Lo ultimo y RECORDAR!! es actualizar el fimware a la ultima version 8.13 ,


---

# 🧩 Zona de Práctica - HPE Aruba

## 🧠 1. Rompecabezas de Palabras

Ordená las letras para formar términos de HPE Aruba:

```
1. AURAB -> __________
2. TCIHWS -> __________
3. NALV -> __________
4. ERTOUR -> __________
5. TNIATN -> __________
```

<details>
<summary>✅ Ver respuestas</summary>

```
1. ARUBA
2. SWITCH
3. VLAN
4. ROUTER
5. TENANT
```

</details>

---

## ✅ 2. Multiple Choice

**Pregunta 1:** ¿Qué es HPE GreenLake?

- A) Un router físico  
- B) Plataforma cloud para gestión de recursos ✅  
- C) Un tipo de cable  
- D) Software antivirus  

---

**Pregunta 2:** ¿Qué se debe hacer al final del procedimiento?

- A) Reiniciar el cliente  
- B) Eliminar el tenant  
- C) Actualizar firmware ✅  
- D) Borrar la configuración  

---

**Pregunta 3:** ¿Qué se crea dentro del tenant?

- A) VLAN  
- B) Sitio ✅  
- C) Switch físico  
- D) Firewall  

---

## 🎯 3. Juego Interactivo (Matching / Disparos)

> ⚠️ Funciona en GitHub Pages

```html
<h3>🎯 Juego HPE Aruba - Encuentra los pares</h3>

<style>
.grid {
  display: grid;
  grid-template-columns: repeat(4, 80px);
  gap: 10px;
}

.card {
  width: 80px;
  height: 80px;
  background-color: #0078D4;
  color: white;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  font-weight: bold;
  border-radius: 10px;
}
</style>

<div class="grid" id="game"></div>

<script>
const items = ['AP', 'AP', 'SW', 'SW', 'VLAN', 'VLAN', 'OS', 'OS'];
let shuffled = items.sort(() => 0.5 - Math.random());

const game = document.getElementById('game');
let selected = [];

shuffled.forEach((item) => {
  const div = document.createElement('div');
  div.className = 'card';
  div.dataset.value = item;
  div.innerText = '?';

  div.onclick = () => {
    if (selected.length < 2 && div.innerText === '?') {
      div.innerText = item;
      selected.push(div);
    }

    if (selected.length === 2) {
      setTimeout(() => {
        if (selected[0].dataset.value !== selected[1].dataset.value) {
          selected[0].innerText = '?';
          selected[1].innerText = '?';
        }
        selected = [];
      }, 600);
    }
  };

  game.appendChild(div);
});
</script>
```
