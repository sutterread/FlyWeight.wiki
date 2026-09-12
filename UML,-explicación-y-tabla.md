<h2>Diagrama de Clases</h2>
<img width="965" height="501" alt="image" src="https://github.com/user-attachments/assets/6164c6d6-16b6-4bfb-be32-2747b5a60a27" />


<h2>Explicación del patrón en el código</h2>

<p>
El problema del Rey Helado es que, al crear cada Gunter completo (tipo + sonido + posición) por separado, se repite información idéntica entre miles de pingüinos. El patrón Flyweight separa esa información en dos partes:
</p>

<ul>
  <li><strong>Estado intrínseco</strong> (compartido, vive en el Flyweight <code>Gunter</code>): <code>tipo</code> y <code>sonido</code>. Solo existen 2 combinaciones posibles en todo el ejército ("Normal"/"Wenk" y "Con sombrero"/"Wenk"), así que solo se necesitan 2 objetos <code>Gunter</code> en memoria, sin importar si el ejército tiene 500 o 1.000.000 de unidades.</li>
  <li><strong>Estado extrínseco</strong> (único por instancia, vive en el contexto <code>PosicionGunter</code>): <code>x</code>, <code>y</code>. Esta parte sí varía en cada pingüino, así que no se puede compartir, pero es muy liviana (dos enteros).</li>
</ul>

<p>
La <code>FabricaGunter</code> es la única autorizada a crear objetos <code>Gunter</code>: mantiene un <code>HashMap&lt;String, Gunter&gt;</code> como pool, y cuando se le pide un tipo que ya existe, devuelve la instancia ya creada en vez de instanciar una nueva. El <code>Main</code> (cliente) nunca crea un <code>Gunter</code> directamente — siempre pasa por la fábrica — y guarda cada posición como un <code>PosicionGunter</code> liviano que solo referencia al <code>Gunter</code> compartido correspondiente.
</p>

<p>
En la versión sin Flyweight, <code>GunterCompleto</code> guarda tanto el estado intrínseco como el extrínseco en cada instancia, así que se crean 1.000.000 de objetos "pesados" en lugar de 2.
</p>

<h2>Tabla comparativa de memoria</h2>

<p>
Medición hecha con <code>MemoryDisplay</code> (<code>Runtime.getRuntime()</code>), usando <strong>1.000.000 de Gunters</strong> en ambas versiones, bajo las mismas condiciones:
</p>

<table>
  <thead>
    <tr>
      <th></th>
      <th>Con Flyweight</th>
      <th>Sin Flyweight</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Objetos de gran tamaño (Gunter/GunterCompleto)</td>
      <td>2</td>
      <td>1.000.000</td>
    </tr>
    <tr>
      <td>Memoria antes (MB)</td>
      <td>9</td>
      <td>9</td>
    </tr>
    <tr>
      <td>Memoria después (MB)</td>
      <td>34</td>
      <td>43</td>
    </tr>
    <tr>
      <td>Memoria consumida (MB)</td>
      <td>25</td>
      <td>34</td>
    </tr>
  </tbody>
</table>

<blockquote>
  <p>
  Con Flyweight, el costo de crear el ejército completo fue de 25 MB. Sin Flyweight, el mismo ejército costó 34 MB — un 36% más de memoria para simular exactamente los mismos 1.000.000 de pingüinos. La diferencia se explica porque, en la versión sin Flyweight, cada uno de los 1.000.000 de objetos <code>GunterCompleto</code> carga su propia copia del tipo y el sonido, mientras que con Flyweight esos datos existen una sola vez y son compartidos por los 1.000.000 de <code>PosicionGunter</code>.
  </p>
</blockquote>

<h2>Salida de consola (versión con Flyweight)</h2>

<pre><code>[Memoria] ANTES de crear el ejercito (con Flyweight) -> 9 MB
[Fabrica] Creando nuevo Gunter Flyweight de tipo: Normal
[Fabrica] Creando nuevo Gunter Flyweight de tipo: Con sombrero
[Memoria] DESPUES de crear el ejercito (con Flyweight) -> 34 MB

Total de pinguinos simulados: 1000000
Total de objetos Flyweight (Gunter) creados: 2
</code></pre>

<h2>Salida de consola (versión sin Flyweight)</h2>

<pre><code>[Memoria] ANTES de crear el ejercito (sin Flyweight) -> 9 MB
[Memoria] DESPUES de crear el ejercito (sin Flyweight) -> 43 MB

Total de pinguinos simulados: 1000000
Total de objetos GunterCompleto creados: 1000000
</code></pre>

<p>
<em>Nota: esta medición se corrió con <code>CANTIDAD_GUNTERS = 1000000</code> solo para que el ahorro de memoria fuera visible; el <code>Main</code> entregado en el repositorio usa <code>CANTIDAD_GUNTERS = 500</code> según el requisito literal del taller.</em>
</p>