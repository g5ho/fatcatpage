<div>Super duper rotund large cat.</div>

<div>I would say <a href = "https://www.pokemon.com/us/pokedex/purugly">Purrugly</a> is pretty large.</div>

<style>
  @keyframes growOnLoad {
    0% {
      transform: scale(0.1); /* Starts small */
      opacity: 0;
    }
    85%, 99%{
      transform: scale(8);   /* Grows to full size */
      opacity: 1;
    }
    100% {
      transform: scale(1);   /* Grows to full size */
      opacity: 1;
    }
  }

  .blow-up-image {
    animation: growOnLoad 3s ease-out 1.5s both;
    display: block;
    max-width: 100%;
  }
</style>

<img src="purrugly.png" alt="Huge ahh Pokemon cat, Purrugly" class="blow-up-image" />
