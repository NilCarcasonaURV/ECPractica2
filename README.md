# Processador MIPS monocicle

Implementació en TkGate d'un processador MIPS monocicle de 32 bits desenvolupada per a la pràctica 2 de l'assignatura **Estructura de Computadors** (URV, curs 2025/2026).

El processador executa totes les instruccions en un sol cicle de rellotge (`CPI = 1`) i inclou les tres fases de la pràctica: ISA bàsic, instruccions ampliades i entrada/sortida mitjançant terminal TTY.

## Contingut

- [Arquitectura](#arquitectura)
- [Repertori d'instruccions](#repertori-dinstruccions)
- [Instruccions ampliades](#instruccions-ampliades)
- [Entrada i sortida TTY](#entrada-i-sortida-tty)
- [Fitxers del projecte](#fitxers-del-projecte)
- [Execució i proves](#execució-i-proves)
- [Configuració i restriccions](#configuració-i-restriccions)
- [Implementació](#implementació)

## Arquitectura

El disseny està organitzat en dues unitats:

- **Unitat de procés:** comptador de programa, memòria d'instruccions, banc de 32 registres de 32 bits, unitat aritmètico-lògica, memòria de dades i lògica de salts.
- **Unitat de control:** implementada de manera microprogramada mitjançant les memòries `inst.mem` i `funct.mem`. Genera les senyals `RegDst`, `Branch`, `Jump`, `MemRead`, `MemToReg`, `ALUCtrl`, `ALUOp`, `MemWrite`, `ALUSrc` i `RegWrite`.

La memòria d'instruccions i la memòria de dades són independentment carregables i utilitzen paraules de 32 bits. Per tant, les adreces consecutives del PC s'incrementen d'1 en 1, en lloc de sumar 4.

## Repertori d'instruccions

| Tipus | Instrucció | Operació |
|---|---|---|
| R | `add rd, rs, rt` | `rd = rs + rt` |
| R | `sub rd, rs, rt` | `rd = rs - rt` |
| R | `and rd, rs, rt` | `rd = rs AND rt` |
| R | `or rd, rs, rt` | `rd = rs OR rt` |
| R | `slt rd, rs, rt` | `rd = 1` si `rs < rt`; altrament `rd = 0` |
| I | `lw rt, imm(rs)` | `rt = Memoria[rs + imm]` |
| I | `sw rt, imm(rs)` | `Memoria[rs + imm] = rt` |
| I | `beq rs, rt, imm` | Si `rs == rt`, salta a `PC + imm` |
| J | `j imm` | Salta a l'adreça `imm` |

El codi bàsic utilitza els següents valors d'operació i funció:

| Instrucció | Op | Funció |
|---|---:|---:|
| `add` | `0x00` | `0x20` |
| `sub` | `0x00` | `0x22` |
| `and` | `0x00` | `0x24` |
| `or` | `0x00` | `0x25` |
| `slt` | `0x00` | `0x2A` |
| `lw` | `0x23` | - |
| `sw` | `0x2B` | - |
| `beq` | `0x04` | - |
| `j` | `0x02` | - |

## Instruccions ampliades

### XORNI

```assembly
xorni $a, $b, imm16
```

Calcula:

```text
$a = $b XOR (~sign_extend(imm16))
```

S'ha codificat amb l'operació **`0x1F`** i s'ha extès el camí de dades i la unitat de control perquè el resultat condueixi al banc de registres.

### PADDM

```assembly
paddm $a, label($b)
```

Si el contingut original de `$a` és estrictament positiu, executa:

```text
$a = $a + Memoria[$b + label]
```

S'ha codificat amb l'operació **`0x2F`** i incorpora una comprovació de signe abans d'activar l'escriptura al banc de registres.

## Entrada i sortida TTY

Quan una instrucció `lw` o `sw` utilitza l'etiqueta `0xFFFF`, el processador redirecciona l'accés a la interfície TTY.

```assembly
lw $a, 0xFFFF($zero)
sw $a, 0xFFFF($zero)
```

- **Lectura:** retorna el caràcter ASCII dels 8 bits inferiors i col·loca el senyal `RTS` al bit 8 (`PortTTY[0] | RTS << 8`).
- **Escriptura:** escriu al TTY els 8 bits inferiors del registre origen.
- **Detecció d'entrada:** el programari pot comprovar el bit de RTS/tecla disponible.

La implementació incorpora els senyals necessaris del TTY de TkGate i conserva el comportament habitual de `lw` i `sw` per a qualsevol altra etiqueta.

## Fitxers del projecte

| Fitxer | Descripció |
|---|---|
| `CPU.v` | Circuit principal del processador, unitat de procés i unitat de control |
| `ALU.v` | Prototip i mòduls de suport de la unitat aritmètico-lògica |
| `Adder.v` | Sumadors i mòduls aritmètics personalitzats |
| `GenRetard.v` | Mòdul de retard utilitzat per al sincronisme del disseny |
| `inst.mem` | Microprograma: camp d'operació de la unitat de control |
| `funct.mem` | Microprograma: camp de funció per a les instruccions tipus R |
| `*.mem` | Imatges de memòria i programes de prova |
| `*.gss` | Scripts de càrrega i execució de TkGate |

## Execució i proves

Requisits de l'entorn:

1. TkGate versió 1.8.7 o compatible.
2. Obrir `CPU.v` com a circuit principal.
3. Executar la càrrega i prova corresponent des de TkGate amb un fitxer `.gss`.

Cada script fa càrrega de les memòries de codi i dades i inicialitza el rellotge. Exemple: `script_echo.gss` carrega `echo.mem`, `inst.mem` i `funct.mem`.

| Script | Programa / objectiu |
|---|---|
| `script.gss`, `script2.gss` | Proves bàsiques i multiplicació |
| `script_xorni.gss` | Prova de `xorni` |
| `script_paddm.gss`, `script_paddm1.gss` | Proves de `paddm` |
| `script_echo.gss` | Echo del TTY |
| `script_prova_tty.gss` | Prova d'escriptura TTY |
| `script_prova_tty_propia.gss` | Mostra i eco propi mitjançant TTY |
| `script_prova_sumatori_llista.gss` | Recórrer i sumar una llista |

Els fitxers `.mem` contenen dades i instruccions en hexadecimal. Les direccions comencen per `0x0`, i les dades utilitzades per les proves s'ubiquen habitualment a partir de l'adreça `0x64`.

### Prova manual recomanada

1. Reiniciar el circuit i comprovar que el PC torna a `0`.
2. Carregar una de les imatges `.mem`.
3. Executar cicles de rellotge i observar PC, instrucció i resultats.
4. Comprovar els valors del banc de registres i de la memòria de dades.
5. Per a TTY, comprovar tant les lectures/escriptures com el senyal RTS.

## Configuració i restriccions

### Requisits generals

- La pràctica s'ha de realitzar amb l'aplicació **TkGate**.
- El processador ha de ser **monocicle** i basat en la arquitectura MIPS, amb un CPI teòric de 1.
- Hi ha dues unitats diferenciades: la **unitat de procés** i la **unitat de control**.
- La memòria d'instruccions i la memòria de dades s'implementen com a components separats.
- Les instruccions i les adreces tenen una mida de 32 bits.
- El banc de registres té **32 registres** i utilitza senyals de 5 bits per seleccionar els registres.
- Per simplificar el disseny, les memòries consideren paraules de 4 bytes i el PC avança una unitat per instrucció consecutiva, en lloc de sumar 4.

### Restriccions del rellotge i els retards

- Només hi pot haver **una sola senyal de rellotge global** que activi la càrrega dels components seqüencials.
- El rellotge real no pot modificar-se: no es pot variar la durada del flanc alt ni del flanc baix.
- Els **retards predeterminats dels components lògics i dels mòduls de TkGate no es poden modificar**.
- Qualsevol ajust de sincronisme necessari s'ha de fer mitjançant elements addicionals o senyals pròpies, sense alterar els retards dels components originals.
- El criteri de cost hardware i temps de cicle s'aplica exclusivament a implementacions que siguin funcionals i completes.

### Unitat de control

- La unitat de control ha d'implementar-se obligatòriament de manera **microprogramada**.
- Està prohibida una implementació purament cableada de la unitat de control.
- La unitat de control rep el camp d'operació i, quan sigui necessari, el camp de funció de la instrucció.
- A partir d'aquests camps genera les senyals de control del processador.
- La pràctica assumeix una implementació separada en **control** i **ALU control**, tot i que es pot optar per un únic mòdul si es manté el comportament requerit.
- `PCSrc` no és una senyal pròpia de la unitat de control i s'ha de generar a partir de les senyals i resultats necessaris del camí de dades.
- `inst.mem` conté la microprogramació associada al camp d'operació i `funct.mem` conté la microprogramació associada al camp de funció.
- El microprograma ha de permetre activar o desactivar cada senyal segons el tipus d'instrucció, incloent-hi els casos en què una senyal és indiferent.

### Implementació obligatòria

- Han d'implementar-se totes les instruccions bàsiques: `add`, `sub`, `and`, `or`, `slt`, `lw`, `sw`, `beq` i `j`.
- S'han d'afegir les instruccions ampliades `xorni` i `paddm` amb les codificacions pròpies documentades.
- S'ha d'implementar la entrada i sortida TTY mitjançant E/S mapeada en memòria quan el camp `label` val `0xFFFF`.
- Les instruccions `lw` i `sw` han de mantenir el comportament habitual amb qualsevol altre valor de `label`.
- S'han de realitzar proves conjuntes del repertori bàsic i almenys una prova pròpia de les ampliacions i del TTY.
- Els resultats s'han de verificar mitjançant interruptors, DIP, LEDs i visualitzadors quan siguin útils per al seguiment i la depuració.

### Grup i evaluació

- La pràctica es realitza en **grups de dues persones**.
- Cada integrant ha de preparar i presentar el seu propi disseny i els seus resultats durant una entrevista conjunta amb el professor.
- L'avaluació és conjunta pel treball realitzat, però individual segons les respostes i explicacions de cada membre del grup.
- Durant l'entrevista es comprovarà el funcionament dels circuits amb tots els membres presents.

Cada fase té la puntuació següent:

| Fase | Contingut | Puntuació |
|---|---|---:|
| Fase 1 | ISA bàsic i unitats de procés i control | 4 punts |
| Fase 2 | Instruccions `xorni` i `paddm` | 4 punts |
| Fase 3 | Entrada i sortida TTY | 2 punts |

Entre les implementacions completes i funcionals s'atorguen fins a dos tipus de punts addicionals a la nota final de l'assignatura, sempre que aquesta sigui almenys 5:

- **Cost hardware menor:** la menor àrea estimada (`estimated area`) obté 1 punt i la segona menor obté 0.5 punts.
- **Temps de cicle menor:** el menor temps de cicle obté 1 punt i el segon menor obté 0.5 punts.
- En cas d'empat, els punts corresponents es reparteixen a parts iguals entre els grups empatats.


## Implementació

L'arquitectura utilitza diversos mòduls personalitzats orientats a la correcció i a la reducció d'àrea i retard. Els cinc següents mereixen una explicació més detallada perquè formen part crítica de l'ALU i del sincronisme de la memòria.

### Sumador de 32 bits: `Adder32b`

`Adder32b` divideix els operands en dues meitats de 16 bits i implementa una arquitectura de **carry select**:

```text
A[31:0] ─┬─ A[15:0]  ─┐
         └─ A[31:16] ─┤
                       ├─ Adder32b ─> S[31:0]
B[31:0] ─┬─ B[15:0]  ─┤
         └─ B[31:16] ─┘
                       └─ c_out
```

Els passos interns són els següents:

1. `A[15:0]` i `B[15:0]` entren a un `Adder16b` juntament amb `c_in`.
2. Aquest bloc genera `S[15:0]` i el carry `c15` que surt de la meitat baixa.
3. La meitat alta es calcula dues vegades a l'interior de `Adder32b`: un cop assumint carry d'entrada 0 i un altre assumint carry d'entrada 1.
4. Un multiplexor selecciona la versió correcta de `S[31:16]` i el carry final segons el valor real de `c15`.

D'aquesta manera no cal esperar que la suma baixa només pugui generar un únic recorregut abans de començar amb la suma alta: les dues possibilitats de la meitat alta ja s'han calculat. El senyal `c_out` és el carry que surt de tot el nombre de 32 bits i `c_in` permet reutilitzar el sumador en operacions encadenades.

L'`Adder16b` aplica el mateix principi per blocs de 8 bits. Aquests blocs acaben dependents de sumadors d'un bit i de portes lògiques per generar carry i suma. El circuit conté variants dels sumadors d'un bit, `CPA1bF` i `CPA1bM`, que es reutilitzen per ajustar àrea i temps de propagació.

El sumador és compartit per totes les operacions que necessiten suma i pels càlculs del camí de dades. En la resta, l'ALU alimenta `Adder32b` amb el complement d'un dels operands i estableix el carry d'entrada adequat.

### Reducció d'una paraula amb `OPTAND32b`

`OPTAND32b` calcula la reducció AND de tots els bits d'una paraula de 32 bits:

```text
s = A[31] AND A[30] AND ... AND A[1] AND A[0]
```

El resultat només és 1 quan cada bit d'entrada és 1. Això és diferent d'un AND entre dues paraules de 32 bits, que conserva 32 sortides.

La implementació divideix el problema jeràrquicament:

```text
A[31:16] ─> OPTAND16b ─┐
                        ├─ AND ─> s
A[15:0]  ─> OPTAND16b ─┘
```

Cada `OPTAND16b` se subdivideix en quatre blocs `OPTAND4b`. L'`OPTAND4b` calcula l'AND dels seus quatre bits i genera un bit intermedi que l'estructura superior combina amb els blocs veïns.

Aquest disseny permet:

- comprovar si una paraula és tota uns;
- reutilitzar blocs petits de 4 bits;
- reduir la profunditat del camí respecte a encadenar una porta AND després d'una altra.

Al repositori, `OPTAND32b` s'utilitza juntament amb altres comparacions i lògiques de condició, especialment quan cal analitzar una paraula completa.

### Reducció d'una paraula amb `OPTOR32b`

`OPTOR32b` calcula la reducció OR de tots els bits d'una paraula:

```text
s = A[31] OR A[30] OR ... OR A[1] OR A[0]
```

El resultat és 1 quan qualsevol bit de la paraula és 1 i és 0 només si tots els bits són 0. És l'equivalent OR a `OPTAND32b`.

La jerarquia també és modular:

```text
A[31:16] ─> OPTOR16b ─┐
                       ├─ OR ─> s
A[15:0]  ─> OPTOR16b ─┘
```

`OPTOR16b` divideix la paraula en dos blocs de 8 bits i `OPTOR8b` els divideix en blocs de 4 bits. `OPTOR4b` és el bloc base i genera l'OR dels quatre bits.

En el circuit actual, `OPTOR32b` participa en `CMPNUM`: permet distingir si una paraula és zero i, combinada amb el bit de signe i altres senyals, calcula les condicions negativa i positiva.

### Selecció del resultat de l'ALU: `RSelect`

`RSelect` implementa el multiplexor final de l'ALU. Les operacions aritmètiques i lògiques se calculen en paral·lel i aquest mòdul selecciona la sortida que correspon a `opt[3:0]`.

| `opt` | Entrada seleccionada | Operació |
|---:|---|---|
| `0000` | `D0` | AND |
| `0001` | `D1` | OR |
| `0010` | `D2` | Suma |
| `0101` | `D5` | XOR/XORNI |
| `0110` | `D6` | Resta |
| `0111` | `D7` | SLT |

El valor no és una conversió directa dins d'una única ROM: `RSelect` descodifica cada combinació de `opt` i activa una única sortida tipus `bufif1`. Els altres candidats es mantenen desactivats i només el resultat corresponent passa a `OUTPUT0`.

L'avantatge d'aquesta estructura és que totes les operacions poden calcular-se alhora. El cost és més hardware que una cadena de càlcul seqüencial, però el camí queda més ràpid i els candidats es poden reutilitzar sense tenir lògica diferent per a cada instrucció.

L'ALU també genera una sortida independent `z`. Primer calcula `A - B` i aplica `OPTOR32b` sobre el resultat; si el resultat és zero, `OPTOR32b` dona 0 i la inversió final dona `z = 1`.

### Retard i sincronisme: `Retard179`

`Retard179` és un mòdul lògic de retard creat per ajustar el moment en què la memòria de dades rep el rellotge. No modifica el rellotge global ni els temps de les portes originals.

En la implementació:

```text
rellotge global ─> Retard179 ─> rellotge de MEM
```

No és un registre ni un nou oscil·lador. El seu disseny genera un camí combinacional llarg a partir d'una gran xarxa de portes i senyals zero. El nombre `179` identifica aquesta versió concreta del mòdul i el retard físic calculat per al disseny.

El component té una entrada `a` i una sortida `s` que conserva l'estat lògic d'entrada. Internament utilitza una porta XOR amb moltes entrades connectades a zero i una entrada a `a`; en la lògica XOR, els zeros no alteren el valor i la sortida torna a seguir `a` després del recorregut físic.

La seva funció al processador és sincronitzar l'escriptura i la lectura de la memòria sense variar l'amplitud ni la durada dels flancs del rellotge real. En el circuit principal, `w46` és la referència de rellotge que entra a `Retard179`; la sortida `w29` s'aplica al senyal `clk` del mòdul `MEM`.

Cal distingir entre dues idees:

- **rellotge global:** activa el banc de registres i altres elements seqüencials;
- **camí retardat de memòria:** desfasat mitjançant `Retard179` per evitar que la RAM observe l'escriptura i la lectura abans que l'adreça i les dades siguin estables.

Aquesta solució és pròpia del disseny perquè les regles de la pràctica no permeten modificar els paràmetres originals de retard de les portes de TkGate ni els temps del rellotge.

Aquesta porta permet comprimir el cami critic de la memòria, ja que el retard generat per Retard179 és el retard del cami `Banc de registres -> Calcular memòria -> multiplexor ALU -> multiplexor MEM`
