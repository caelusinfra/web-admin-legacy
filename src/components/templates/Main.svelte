<script lang="ts">
	import Footer from "./Footer.svelte";
	import Header from "./Header.svelte";
	import SideNav from "./SideNav.svelte";
</script>


<style>
	main {
		min-height: 90vh;
	}
	div.container-fluid {
		min-height: 100vh;
	}
</style>

<Header />

<div class="container-fluid">
    <div class="row">
        <!-- Sidebar: Shrunk to col-md-2 and col-lg-1 -->
        <nav id="sidebarMenu" class="col-md-2 col-lg-1 d-md-block text-white sidebar collapse">
            <SideNav />
        </nav>

        <!-- Main Content: Centered using mx-auto and adjusted column widths -->
        <main class="col-md-9 col-lg-10 mx-auto px-md-4 mt-4 flex-shrink-0">
            <slot />
        </main>
    </div>
</div>
<Footer />


