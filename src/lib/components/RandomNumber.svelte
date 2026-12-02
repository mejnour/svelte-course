<script lang="ts">
	import { untrack } from "svelte";

    let randomNumber = $state(Math.floor(Math.random() * 10));
    let doubleRandomNumber = $derived(randomNumber * 2);
    let history: number[] = $state([untrack(() => randomNumber)]);

    // efects como este só funcionam quando o valor de randomNumber muda.
    // nos casos em que o valor não é alterado (se gera o mesmo valor),
    // não existe um push efetivo. A solução é transferir a responsabilidade
    // para um elemento que execute sequencialmente, como dentro do efeito
    // do botão onclick
    // $effect(() => {
    //     randomNumber;
    //     untrack(() => {
    //         history.push(randomNumber)
    //     });
    // })

    // let doubleRandomNumber = $state();
    // effects são colocados numa microqueue, portanto, não
    // são boas opções para valores que precisam atualizar imediatamente;
    // nestes casos é sempre melhor usar um $derived(), que é sync.
    // $effect(() => {
    //     doubleRandomNumber = randomNumber * 2
    // })
</script>

<h2>The random number is: {randomNumber}</h2>
<h2>Double random number is: {doubleRandomNumber}</h2>
<p>
    History: {history}
</p>

<button onclick={() => {
    randomNumber = Math.floor(Math.random() * 10);
    console.log({randomNumber, doubleRandomNumber});

    history.push(randomNumber);
}}>Generate</button>