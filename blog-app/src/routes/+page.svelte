<script>
	// Datos de ejemplo para los posts del blog
	const posts = [
		{
			slug: 'primer-post',
			title: 'Mi Primer Post en el Blog',
			excerpt: 'Este es el contenido de ejemplo para mi primer post. ¡Bienvenidos a mi nuevo blog!',
			date: '2024-01-15',
			author: 'Admin'
		},
		{
			slug: 'segundo-post',
			title: 'Aprendiendo SvelteKit y Bootstrap',
			excerpt: 'En este post exploramos cómo combinar SvelteKit con Bootstrap para crear sitios web modernos.',
			date: '2024-01-20',
			author: 'Admin'
		},
		{
			slug: 'tercer-post',
			title: 'Consejos para Desarrolladores Web',
			excerpt: 'Comparto algunos consejos útiles que he aprendido durante mi carrera como desarrollador web.',
			date: '2024-01-25',
			author: 'Admin'
		}
	];
</script>

<svelte:head>
	<title>Mi Blog - Inicio</title>
	<meta name="description" content="Bienvenido a mi blog personal donde comparto ideas y experiencias sobre desarrollo web." />
</svelte:head>

<div class="row">
	<div class="col-lg-8">
		<h1 class="mb-4">Últimas Publicaciones</h1>
		
		{#each posts as post}
			<article class="card mb-4">
				<div class="card-body">
					<h2 class="card-title">{post.title}</h2>
					<p class="text-muted mb-2">
						<small>Publicado el {new Date(post.date).toLocaleDateString('es-ES')} por {post.author}</small>
					</p>
					<p class="card-text">{post.excerpt}</p>
					<a href="/posts/{post.slug}" class="btn btn-primary">Leer más →</a>
				</div>
			</article>
		{/each}
	</div>
	
	<div class="col-lg-4">
		<div class="card mb-4">
			<div class="card-header bg-primary text-white">
				<h5 class="mb-0">Sobre Mí</h5>
			</div>
			<div class="card-body">
				<p>Hola! Soy un desarrollador web apasionado por crear aplicaciones modernas y eficientes.</p>
				<a href="/about" class="btn btn-outline-primary btn-sm">Más información</a>
			</div>
		</div>
		
		<div class="card mb-4">
			<div class="card-header bg-secondary text-white">
				<h5 class="mb-0">Categorías</h5>
			</div>
			<div class="card-body">
				<ul class="list-unstyled mb-0">
					<li><a href="#" class="text-decoration-none">Desarrollo Web</a></li>
					<li><a href="#" class="text-decoration-none">SvelteKit</a></li>
					<li><a href="#" class="text-decoration-none">Bootstrap</a></li>
					<li><a href="#" class="text-decoration-none">Tutoriales</a></li>
				</ul>
			</div>
		</div>
	</div>
</div>
