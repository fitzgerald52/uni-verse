<script>
  import { navbar } from '$lib/db.js'
</script>

<nav class="block">
  <a href="/">home</a>
  <a href="/planpage">planpage</a>
  <a href="/searchpage">searchpage</a>
  <a href="/loginpage">loginpage</a>
</nav>

<nav class="burger">
  <a href="/">home</a>
  <div class="myLinks">
    <a href="/planpage">planpage</a>
    <a href="/searchpage">searchpage</a>
    <a href="/loginpage">loginpage</a>
  </div>
  <!-- "Hamburger menu" / "Bar icon" to toggle the navigation links -->
  <a href="javascript:void(0);" class="icon" onclick={navbar}>
    <i class="fa fa-bars"></i>
  </a>
</nav>

<style>
  @media only screen and (min-width: 769px) {
    .burger {
      display: none;
    }
    nav {
      margin-bottom: 10px;
      padding: 15px;
      background-color: #495d63;
    }
    a {
      color: aliceblue;
      font-size: 25px;
      padding: 15px;
    }
  }

  .myLinks {
    /* Hide the links inside the navigation menu (except for logo/home) */

    display: none;
  }
  @media only screen and (max-width: 769px) {
    .block {
      display: none;
    }
    nav {
      margin-bottom: 10px;
      padding: 15px;
      background-color: #495d63;
    }
    a {
      color: aliceblue;
      font-size: 15px;
      padding: 10px;
    }
  }
</style>
