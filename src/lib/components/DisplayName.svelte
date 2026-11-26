<script lang="ts">
    let name = "Mejnour";
    let firstName = $state('Ali');
    let lastName = $state('Alaa');
    let fullName = $derived.by(() => {
      console.log('fullName derived')
      return `${firstName} ${lastName}`;
    })
    let username = $state('');
    let src = "https://picsum.photos/250/300";
    let bio = 'Hello tags <b>this</b> is me.';


    $effect (() => {
      if (username || fullName) {
        console.log('User has an username or a full name.');
      }
    })
</script>

<button
  onclick={() => {
    console.log(fullName);
  }}>Get Full Name</button>

<!-- <h1>Hello {name}</h1> -->

<input bind:value={username} />
<input bind:value={firstName} />
<input bind:value={lastName} />
<input bind:value={username} />


<h1>Hello {fullName}</h1>

<img src={src} alt={`Photo of ${name}`} />

<!-- <img src={src} alt="Photo of {name}" /> -->

<p>
  {bio}
</p>

<p>
  {@html bio}
</p>

<style>
  h1 {
    color: red;
  }
</style>
