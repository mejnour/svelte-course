<script lang="ts">
	import { onDestroy, onMount, tick, untrack } from 'svelte';

	let randomNumber = $state(Math.floor(Math.random() * 10));
	let doubleRandomNumber = $derived(randomNumber * 2);
	let history: number[] = $state([untrack(() => randomNumber)]);
	let historyPTag: HTMLParagraphElement;

	// funções de lifecycle - só são executadas uma vez de acordo com
	// o ciclo de vida do componente
	onMount(() => {
		console.log('the component has mounted');
		return () => {
			console.log('the component has unmounted');
		};
	});

	onDestroy(() => {
		console.log('the component is destroyed');
	});

	// já neste caso, o '.pre()' indica que o efeito será executado antes
	// do DOM carregar. Sem o ? em 'historyPTag?', o interpretador levanta
	// um erro, uma vez que a tag ainda não foi carregada por estar
	// fazendo bind com um elemento do DOM. O ? é o verificador de nulidade
	// e printa 'undefined' no console.
	// - - - -
	// no caso em que queremos carregar uma função antes do DOM mas esperar
	// que ela seja executada apenas depois do DOM carregar, podemos usar o
	// tick(), que retorna uma promise que é resolvida depois de todos os
	// promises do DOM terem sido executados.
	$effect.pre(() => {
		history.length;
		console.log('$effect.pre', historyPTag?.innerText);
		tick().then(() => {
			console.log('AFter tick', historyPTag?.innerText);
		});
		return () => {
			console.log('Pre effect cleanup');
		};
	});

	// é seguro usar este tipo de PTag porque os effects só são
	// carregados depois do DOM. Como a variável está fazendo bind
	// uma tag <p>, uma vez que o DOM esteja carregado, a tag
	// estará disponível sem grandes problemas.
	// - - -
	//
	$effect(() => {
		history.length;
		console.log('$effect', historyPTag.innerText);
		return () => {
			console.log('Effect cleanup');
		};
	});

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

<h2>The random number is a: {randomNumber}</h2>
<h2>Double random number is: {doubleRandomNumber}</h2>
<p bind:this={historyPTag}>History: {history}</p>

<button
	onclick={() => {
		randomNumber = Math.floor(Math.random() * 10);
		console.log({ randomNumber, doubleRandomNumber });

		history.push(randomNumber);
	}}>Generate</button
>
