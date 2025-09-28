<script lang="ts">

  import {
    DarkMode,
    Navbar,
    NavLi,
    NavUl,
    NavHamburger,
    NavBrand,
  } from "flowbite-svelte";
  import Profile from "./util/Profile.svelte";
  import { userStore } from "$lib/stores/userStore";

  let { class: className = "" } = $props();
  
  let userState = $derived($userStore);
</script>

<Navbar class={`Navbar navbar-leather ${className}`}>
  <div class="flex flex-grow justify-between">
    <NavBrand href="/">
      <h1 class="text-xl font-bold text-gray-900 dark:text-gray-100">MedSchlr</h1>
    </NavBrand>
  </div>

  <div class="flex md:order-2 items-center gap-3">
    <Profile isNav={true} pubkey={userState.npub || undefined} />
    <NavHamburger class="btn-leather text-sm" />
  </div>

  <NavUl class="ul-leather">
    <NavLi href="/" class="hover:text-primary-600 dark:hover:text-primary-400">Publications</NavLi>
    <NavLi href="/new/compose" class="hover:text-primary-600 dark:hover:text-primary-400">Compose</NavLi>
    <NavLi href="/visualize" class="hover:text-primary-600 dark:hover:text-primary-400">Visualize</NavLi>
    <NavLi href="/start" class="hover:text-primary-600 dark:hover:text-primary-400">Getting Started</NavLi>
    <NavLi href="/events" class="hover:text-primary-600 dark:hover:text-primary-400">Events</NavLi>
    <NavLi href="/my-notes" class="hover:text-primary-600 dark:hover:text-primary-400">My Notes</NavLi>
    <NavLi href="/about" class="hover:text-primary-600 dark:hover:text-primary-400">About</NavLi>
    <NavLi href="/contact" class="hover:text-primary-600 dark:hover:text-primary-400">Contact</NavLi>

    <NavLi>
      <DarkMode btnClass="btn-leather p-0" />
    </NavLi>
  </NavUl>
</Navbar>

