document.addEventListener('DOMContentLoaded', function(){
	const navToggle = document.querySelector('.nav-toggle');
	const siteNav = document.querySelector('.site-nav');

	navToggle?.addEventListener('click', function(){
		const isOpen = siteNav.style.display === 'flex';
		siteNav.style.display = isOpen ? 'none' : 'flex';
	});

	// Close nav when link clicked (mobile)
	document.querySelectorAll('.site-nav a').forEach(a=>{
		a.addEventListener('click', ()=>{
			if(window.innerWidth <= 700){ siteNav.style.display = 'none'; }
		});
	});

	// Simple contact form handling (no backend) — shows a message and clears form
	const form = document.getElementById('contactForm');
	const formMsg = document.getElementById('formMsg');
		form?.addEventListener('submit', function(e){
			e.preventDefault();
			const sending = document.querySelector('.sending');
			sending.style.display = 'block';
			const data = new FormData(form);
			const name = data.get('name');
			// fake sending delay
			setTimeout(()=>{
				sending.style.display = 'none';
				formMsg.textContent = `Obrigado, ${name}! Mensagem recebida.`;
				form.reset();
				setTimeout(()=>{ formMsg.textContent = ''; }, 4000);
			}, 1000);
		});

		// Project modal
		const modal = document.getElementById('projectModal');
		const modalTitle = document.getElementById('modalTitle');
		const modalDesc = document.getElementById('modalDesc');
		const modalTech = document.getElementById('modalTech');
		document.querySelectorAll('.view-btn').forEach(btn=>{
			btn.addEventListener('click', ()=>{
				const card = btn.closest('.project');
				modalTitle.textContent = card.dataset.title;
				modalDesc.textContent = card.dataset.desc;
				modalTech.textContent = card.dataset.tech;
				modal.style.display = 'flex';
				modal.setAttribute('aria-hidden','false');
			});
		});
		document.querySelectorAll('.modal-close, .modal').forEach(el=>{
			el.addEventListener('click', (e)=>{
				if(e.target !== e.currentTarget && !e.currentTarget.classList.contains('modal')) return;
				modal.style.display = 'none';
				modal.setAttribute('aria-hidden','true');
			});
		});

		// Animate skill bars when in view
		const skillBars = document.querySelectorAll('.bar-fill');
		const obs = new IntersectionObserver(entries=>{
			entries.forEach(entry=>{
				if(entry.isIntersecting){
					const el = entry.target;
					el.style.width = el.dataset.fill || '60%';
					obs.unobserve(el);
				}
			});
		}, {threshold:0.3});
		skillBars.forEach(sb=>obs.observe(sb));

		// Smooth scroll for internal links
		document.querySelectorAll('a[href^="#"]').forEach(a=>{
			a.addEventListener('click', function(e){
				const href = this.getAttribute('href');
				if(href === '#') return;
				const target = document.querySelector(href);
				if(target){ e.preventDefault(); target.scrollIntoView({behavior:'smooth', block:'start'}); }
			});
		});

		// Back to top
		const toTop = document.getElementById('toTop');
		window.addEventListener('scroll', ()=>{
			if(window.scrollY > 400) toTop.style.display = 'block'; else toTop.style.display = 'none';
		});
		toTop.addEventListener('click', ()=>window.scrollTo({top:0,behavior:'smooth'}));
});
