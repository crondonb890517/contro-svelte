<script>
	import { page } from '$app/stores';
	
	// Datos de ejemplo para los posts
	const allPosts = {
		'primer-post': {
			title: 'Mi Primer Post en el Blog',
			content: `
				<p class="lead">Este es el contenido completo de mi primer post. ¡Gracias por visitar mi blog!</p>
				
				<p>Lorem ipsum dolor sit amet, consectetur adipiscing elit. Sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat.</p>
				
				<h3>Subtítulo de ejemplo</h3>
				<p>Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.</p>
				
				<div class="alert alert-info" role="alert">
					<strong>Nota:</strong> Este es un ejemplo de cómo se vería una alerta informativa en tu post.
				</div>
				
				<p>Sed ut perspiciatis unde omnis iste natus error sit voluptatem accusantium doloremque laudantium, totam rem aperiam, eaque ipsa quae ab illo inventore veritatis et quasi architecto beatae vitae dicta sunt explicabo.</p>
			`,
			date: '2024-01-15',
			author: 'Admin',
			tags: ['Bienvenida', 'Primeros Pasos']
		},
		'segundo-post': {
			title: 'Aprendiendo SvelteKit y Bootstrap',
			content: `
				<p class="lead">En este post exploramos cómo combinar SvelteKit con Bootstrap para crear sitios web modernos y responsivos.</p>
				
				<h3>¿Por qué SvelteKit?</h3>
				<p>SvelteKit es un framework full-stack para construir aplicaciones web con Svelte. Ofrece una experiencia de desarrollo excepcional con características como:</p>
				<ul>
					<li>Renderizado del lado del servidor (SSR)</li>
					<li>Generación de sitios estáticos (SSG)</li>
					<li>Enrutamiento basado en archivos</li>
					<li>Carga de datos optimizada</li>
				</ul>
				
				<h3>¿Por qué Bootstrap?</h3>
				<p>Bootstrap es uno de los frameworks CSS más populares del mundo. Proporciona:</p>
				<ul>
					<li>Componentes pre-diseñados</li>
					<li>Sistema de grillas responsivo</li>
					<li>Utilidades para diseño rápido</li>
					<li>Amplia documentación y comunidad</li>
				</ul>
				
				<div class="alert alert-success" role="alert">
					<strong>¡Consejo!</strong> La combinación de SvelteKit y Bootstrap te permite prototipar rápidamente mientras mantienes un código limpio y eficiente.
				</div>
			`,
			date: '2024-01-20',
			author: 'Admin',
			tags: ['SvelteKit', 'Bootstrap', 'Tutorial']
		},
		'tercer-post': {
			title: 'Consejos para Desarrolladores Web',
			content: `
				<p class="lead">Comparto algunos consejos útiles que he aprendido durante mi carrera como desarrollador web.</p>
				
				<h3>1. Mantén tu código simple</h3>
				<p>La simplicidad es clave. Un código simple es más fácil de mantener, depurar y entender por otros desarrolladores.</p>
				
				<h3>2. Aprende los fundamentos</h3>
				<p>Antes de saltar a frameworks, asegúrate de tener una base sólida en HTML, CSS y JavaScript.</p>
				
				<h3>3. Practica regularmente</h3>
				<p>La programación es una habilidad que se mejora con la práctica constante. Dedica tiempo cada día o semana a codificar.</p>
				
				<h3>4. Únete a comunidades</h3>
				<p>Participar en comunidades de desarrolladores te ayuda a aprender de otros, compartir conocimientos y mantenerte actualizado.</p>
				
				<div class="alert alert-warning" role="alert">
					<strong>Recuerda:</strong> El aprendizaje continuo es esencial en el mundo del desarrollo web.
				</div>
			`,
			date: '2024-01-25',
			author: 'Admin',
			tags: ['Consejos', 'Carrera', 'Desarrollo']
		}
	};
	
	const slug = $page.params.slug;
	const post = allPosts[slug];
</script>

<svelte:head>
	<title>{post?.title || 'Post no encontrado'} - Mi Blog</title>
	<meta name="description" content={post?.excerpt || 'Lee este post en mi blog'} />
</svelte:head>

{#if post}
	<article class="row">
		<div class="col-lg-8 mx-auto">
			<a href="/" class="btn btn-outline-primary mb-3">← Volver al inicio</a>
			
			<header class="mb-4">
				<h1 class="display-6">{post.title}</h1>
				<p class="text-muted">
					<small>Publicado el {new Date(post.date).toLocaleDateString('es-ES', { 
						year: 'numeric', 
						month: 'long', 
						day: 'numeric' 
					})} por {post.author}</small>
				</p>
				<div class="mb-3">
					{#each post.tags as tag}
						<span class="badge bg-secondary me-1">{tag}</span>
					{/each}
				</div>
			</header>
			
			<hr class="my-4">
			
			<div class="blog-content">
				{@html post.content}
			</div>
			
			<hr class="my-5">
			
			<div class="card bg-light">
				<div class="card-body">
					<h4 class="card-title">¿Te gustó este artículo?</h4>
					<p class="card-text">Compártelo con otros desarrolladores y sigue el blog para más contenido.</p>
					<button class="btn btn-primary btn-sm">Compartir</button>
				</div>
			</div>
		</div>
	</article>
{:else}
	<div class="row">
		<div class="col-lg-8 mx-auto text-center">
			<h1 class="display-4 text-danger">404</h1>
			<h2>Post no encontrado</h2>
			<p class="lead">Lo sentimos, el post que buscas no existe.</p>
			<a href="/" class="btn btn-primary">Volver al inicio</a>
		</div>
	</div>
{/if}

<style>
	.blog-content :global(h3) {
		margin-top: 1.5rem;
		margin-bottom: 1rem;
	}
	
	.blog-content :global(p) {
		margin-bottom: 1rem;
		line-height: 1.7;
	}
	
	.blog-content :global(ul) {
		margin-bottom: 1rem;
	}
	
	.blog-content :global(li) {
		margin-bottom: 0.5rem;
	}
</style>
