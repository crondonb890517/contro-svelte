<script>
	import '../app.css';
</script>

<nav class="navbar navbar-expand-lg navbar-dark bg-primary mb-4">
	<div class="container">
		<a class="navbar-brand" href="/">Mi Blog</a>
		<button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarNav" aria-controls="navbarNav" aria-expanded="false" aria-label="Toggle navigation">
			<span class="navbar-toggler-icon"></span>
		</button>
		<div class="collapse navbar-collapse" id="navbarNav">
			<ul class="navbar-nav ms-auto">
				<li class="nav-item">
					<a class="nav-link" href="/">Inicio</a>
				</li>
				<li class="nav-item">
					<a class="nav-link" href="/about">Acerca de</a>
				</li>
			</ul>
		</div>
	</div>
</nav>

<main class="container">
	<slot />
</main>

<footer class="bg-light text-center text-lg-start mt-5">
	<div class="container p-4">
		<div class="text-center p-3" style="background-color: rgba(0, 0, 0, 0.05);">
			© {new Date().getFullYear()} Mi Blog - Todos los derechos reservados
		</div>
	</div>
</footer>
