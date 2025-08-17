<script setup>
import { ref, onMounted } from 'vue';

const studentData = ref({});
const jadwalData = ref([]);
const pengumumanData = ref([]);
const showJadwalModal = ref(false);
const showPengumumanModal = ref(false);
const editMode = ref(false);
const editIndex = ref(-1);
const darkMode = ref(false);

const toggleDarkMode = () => {
	darkMode.value = !darkMode.value;
	localStorage.setItem('darkMode', darkMode.value);
	applyTheme();
};

const applyTheme = () => {
	if (darkMode.value) {
		document.documentElement.setAttribute('data-bs-theme', 'dark');
		document.querySelector('#themeToggle i').className = 'bi bi-sun-fill';

		document.querySelectorAll('.wave-svg path').forEach((path, index) => {
			if (index === 0) {
				path.setAttribute('fill', '#0f3460');
			} else if (index === 1) {
				path.setAttribute('fill', '#16213e');
			}
		});
	} else {
		document.documentElement.setAttribute('data-bs-theme', 'light');
		document.querySelector('#themeToggle i').className = 'bi bi-moon-fill';

		document.querySelectorAll('.wave-svg path').forEach((path, index) => {
			if (index === 0) {
				path.setAttribute('fill', 'white');
			} else if (index === 1) {
				path.setAttribute('fill', '#FF894F');
			}
		});
	}
};

onMounted(async () => {
	const loggedInStudent = localStorage.getItem('loggedInStudent');
	if (loggedInStudent) {
		studentData.value = JSON.parse(loggedInStudent);
	}

	const savedMode = localStorage.getItem('darkMode');
	if (savedMode === 'true') {
		darkMode.value = true;
	}
	applyTheme();

	await fetchData();
});

const jadwalForm = ref({
	hari: '',
	jam: '',
	mata_pelajaran: '',
});

const pengumumanForm = ref({
	isi: '',
	tanggal: new Date().toISOString().split('T')[0],
});

const handleLogout = () => {
	localStorage.removeItem('loggedInStudent');
	window.location.href = '/login';
};

const fetchData = async () => {
	try {
		const jadwalResponse = await fetch('http://localhost:3001/api/jadwal');
		jadwalData.value = await jadwalResponse.json();

		const pengumumanResponse = await fetch('http://localhost:3001/api/pengumuman');
		pengumumanData.value = await pengumumanResponse.json();
	} catch (error) {
		console.error('Error fetching data:', error);
	}
};

const openJadwalModal = (mode = 'add', index = -1) => {
	editMode.value = mode === 'edit';
	editIndex.value = index;

	if (mode === 'edit') {
		const item = jadwalData.value[index];
		jadwalForm.value = { ...item };
	} else {
		jadwalForm.value = { hari: '', jam: '', mata_pelajaran: '' };
	}

	showJadwalModal.value = true;
};

const openPengumumanModal = (mode = 'add', index = -1) => {
	editMode.value = mode === 'edit';
	editIndex.value = index;

	if (mode === 'edit') {
		const item = pengumumanData.value[index];
		pengumumanForm.value = {
			isi: item.isi,
			tanggal: new Date(item.tanggal).toISOString().split('T')[0],
		};
	} else {
		pengumumanForm.value = { isi: '', tanggal: new Date().toISOString().split('T')[0] };
	}

	showPengumumanModal.value = true;
};

const saveJadwal = async () => {
	try {
		if (editMode.value) {
			await fetch(`http://localhost:3001/api/jadwal/${editIndex.value}`, {
				method: 'PUT',
				headers: { 'Content-Type': 'application/json' },
				body: JSON.stringify(jadwalForm.value),
			});
		} else {
			await fetch('http://localhost:3001/api/jadwal', {
				method: 'POST',
				headers: { 'Content-Type': 'application/json' },
				body: JSON.stringify(jadwalForm.value),
			});
		}

		showJadwalModal.value = false;
		await fetchData();
	} catch (error) {
		console.error('Error saving jadwal:', error);
	}
};

const savePengumuman = async () => {
	try {
		if (editMode.value) {
			await fetch(`http://localhost:3001/api/pengumuman/${editIndex.value}`, {
				method: 'PUT',
				headers: { 'Content-Type': 'application/json' },
				body: JSON.stringify(pengumumanForm.value),
			});
		} else {
			await fetch('http://localhost:3001/api/pengumuman', {
				method: 'POST',
				headers: { 'Content-Type': 'application/json' },
				body: JSON.stringify(pengumumanForm.value),
			});
		}

		showPengumumanModal.value = false;
		await fetchData();
	} catch (error) {
		console.error('Error saving pengumuman:', error);
	}
};

const deleteJadwal = async (index) => {
	if (confirm('Yakin ingin menghapus jadwal ini?')) {
		try {
			await fetch(`http://localhost:3001/api/jadwal/${index}`, {
				method: 'DELETE',
			});
			await fetchData();
		} catch (error) {
			console.error('Error deleting jadwal:', error);
		}
	}
};

const deletePengumuman = async (index) => {
	if (confirm('Yakin ingin menghapus pengumuman ini?')) {
		try {
			await fetch(`http://localhost:3001/api/pengumuman/${index}`, {
				method: 'DELETE',
			});
			await fetchData();
		} catch (error) {
			console.error('Error deleting pengumuman:', error);
		}
	}
};

onMounted(async () => {
	const loggedInStudent = localStorage.getItem('loggedInStudent');
	if (loggedInStudent) {
		studentData.value = JSON.parse(loggedInStudent);
	}

	await fetchData();
});
</script>

<template>
	<body>
		<!-- nabar -->
		<nav class="navbar navbar-expand-lg navbar-light shadow fixed-top">
			<div class="container">
				<a
					class="navbar-brand"
					href="#"
					>Dashboard</a
				>
				<button
					class="navbar-toggler"
					type="button"
					data-bs-toggle="collapse"
					data-bs-target="#navbarNav"
				>
					<span class="navbar-toggler-icon"></span>
				</button>
				<div
					class="collapse navbar-collapse"
					id="navbarNav"
				>
					<ul class="navbar-nav ms-auto">
						<!-- <li class="nav-item ms-2">
							<button
								class="btn btn-outline-primary"
								id="themeToggle"
								@click="toggleDarkMode"
							>
								<i class="bi bi-moon-fill"></i>
							</button>
						</li> -->
						<li class="nav-item">
							<a
								class="nav-link"
								href="#jadwal"
								>Jadwal</a
							>
						</li>
						<li class="nav-item">
							<a
								class="nav-link"
								href="#pengumuman"
								>Pengumuman</a
							>
						</li>
						<li class="nav-item dropdown">
							<a
								class="nav-link dropdown-toggle"
								href="#"
								role="button"
								data-bs-toggle="dropdown"
							>
								Kelola Data
							</a>
							<ul class="dropdown-menu">
								<li>
									<a
										class="dropdown-item"
										href="#"
										@click="openJadwalModal()"
										>Tambah Jadwal</a
									>
								</li>
								<li>
									<a
										class="dropdown-item"
										href="#"
										@click="openPengumumanModal()"
										>Tambah Pengumuman</a
									>
								</li>
							</ul>
						</li>
						<li class="nav-item">
							<button
								class="btn btn-warning"
								@click="handleLogout"
							>
								Logout
							</button>
						</li>
					</ul>
				</div>
			</div>
		</nav>
		<!-- navbar akhir -->
		<!-- home -->
		<div
			class="jumbotron text-center pt-5"
			id="home"
		>
			<img
				:src="studentData.foto || 'https://via.placeholder.com/150'"
				alt="Student Photo"
				width="200px"
				class="rounded-circle img-thumbnail"
			/>
			<h1 class="display-4">{{ studentData.nama || 'Welcome' }}</h1>
			<p class="lead">{{ studentData.kelas || 'Student' }} | {{ studentData.nis || '-' }}</p>
			<svg
				xmlns="http://www.w3.org/2000/svg"
				viewBox="0 0 1440 320"
				class="wave-svg"
			>
				<path
					fill="white"
					fill-opacity="1"
					d="M0,256L20,245.3C40,235,80,213,120,176C160,139,200,85,240,69.3C280,53,320,75,360,80C400,85,440,75,480,101.3C520,128,560,192,600,208C640,224,680,192,720,170.7C760,149,800,139,840,144C880,149,920,171,960,192C1000,213,1040,235,1080,250.7C1120,267,1160,277,1200,272C1240,267,1280,245,1320,208C1360,171,1400,117,1420,90.7L1440,64L1440,320L1420,320C1400,320,1360,320,1320,320C1280,320,1240,320,1200,320C1160,320,1120,320,1080,320C1040,320,1000,320,960,320C920,320,880,320,840,320C800,320,760,320,720,320C680,320,640,320,600,320C560,320,520,320,480,320C440,320,400,320,360,320C320,320,280,320,240,320C200,320,160,320,120,320C80,320,40,320,20,320L0,320Z"
				></path>
			</svg>
		</div>
		<!-- home akhir -->

		<!-- jadwal -->
		<section
			id="jadwal"
			class="py-5"
		>
			<div class="container">
				<div class="row text-center mb-5">
					<div class="col">
						<h2>Jadwal Pelajaran</h2>
						<p class="text-muted">Jadwal mata pelajaran mingguan</p>
					</div>
				</div>
				<div class="row">
					<div
						v-for="(item, index) in jadwalData"
						:key="index"
						class="col-md-4 mb-4"
					>
						<div class="card h-100 shadow-sm">
							<div class="card-header text-white d-flex justify-content-between align-items-center">
								<h5 class="card-title mb-0">{{ item.hari }}</h5>
								<div>
									<button
										class="btn btn-sm btn-light me-1"
										@click="openJadwalModal('edit', index)"
									>
										<i class="bi bi-pencil"></i>
									</button>
									<button
										class="btn btn-sm btn-danger"
										@click="deleteJadwal(index)"
									>
										<i class="bi bi-trash"></i>
									</button>
								</div>
							</div>
							<div class="card-body">
								<h6 class="card-subtitle mb-2 text-muted">{{ item.jam }}</h6>
								<p class="card-text">{{ item.mata_pelajaran }}</p>
							</div>
						</div>
					</div>
				</div>
			</div>
		</section>
		<!-- jadwal akhir -->

		<svg
			xmlns="http://www.w3.org/2000/svg"
			viewBox="0 0 1440 320"
			class="wave-svg"
		>
			<path
				fill="#FF894F"
				fill-opacity="1"
				d="M0,128L40,112C80,96,160,64,240,64C320,64,400,96,480,96C560,96,640,64,720,48C800,32,880,32,960,58.7C1040,85,1120,139,1200,133.3C1280,128,1360,64,1400,32L1440,0L1440,320L1400,320C1360,320,1280,320,1200,320C1120,320,1040,320,960,320C880,320,800,320,720,320C640,320,560,320,480,320C400,320,320,320,240,320C160,320,80,320,40,320L0,320Z"
			></path>
		</svg>

		<!-- pengumuman -->
		<section
			id="pengumuman"
			class="py-5"
		>
			<div class="container">
				<div class="row text-center mb-5">
					<div class="col">
						<h2>Pengumuman</h2>
						<p class="text-muted">Informasi terbaru dan pengumuman penting</p>
					</div>
				</div>
				<div class="row">
					<div
						v-for="(item, index) in pengumumanData"
						:key="index"
						class="col-md-6 mb-4"
					>
						<div class="card h-100 shadow-sm">
							<div class="card-body">
								<div class="d-flex justify-content-between align-items-start mb-3">
									<span class="badge bg-success">{{ new Date(item.tanggal).toLocaleDateString('id-ID') }}</span>
									<div>
										<button
											class="btn btn-sm btn-outline-primary me-1"
											@click="openPengumumanModal('edit', index)"
										>
											<i class="bi bi-pencil"></i>
										</button>
										<button
											class="btn btn-sm btn-outline-danger"
											@click="deletePengumuman(index)"
										>
											<i class="bi bi-trash"></i>
										</button>
									</div>
								</div>
								<p class="card-text">{{ item.isi }}</p>
							</div>
							<div class="card-footer bg-transparent">
								<small class="text-muted">
									<i class="bi bi-calendar-event me-1"></i>
									{{
										new Date(item.tanggal).toLocaleDateString('id-ID', {
											weekday: 'long',
											year: 'numeric',
											month: 'long',
											day: 'numeric',
										})
									}}
								</small>
							</div>
						</div>
					</div>
				</div>
			</div>
		</section>
		<!-- pengumuman akhir -->

		<!-- add jadwal -->
		<div
			v-if="showJadwalModal"
			class="modal-backdrop"
		>
			<div class="modal-content">
				<div class="modal-header">
					<h5>{{ editMode ? 'Edit' : 'Tambah' }} Jadwal</h5>
					<button @click="showJadwalModal = false">&times;</button>
				</div>
				<div class="modal-body">
					<form @submit.prevent="saveJadwal">
						<div class="mb-3">
							<label class="form-label">Hari</label>
							<input
								v-model="jadwalForm.hari"
								type="text"
								class="form-control"
								required
							/>
						</div>
						<div class="mb-3">
							<label class="form-label">Jam</label>
							<input
								v-model="jadwalForm.jam"
								type="text"
								class="form-control"
								required
							/>
						</div>
						<div class="mb-3">
							<label class="form-label">Mata Pelajaran</label>
							<input
								v-model="jadwalForm.mata_pelajaran"
								type="text"
								class="form-control"
								required
							/>
						</div>
						<div class="d-flex justify-content-end">
							<button
								type="button"
								class="btn btn-secondary me-2"
								@click="showJadwalModal = false"
							>
								Batal
							</button>
							<button
								type="submit"
								class="btn btn-primary"
							>
								Simpan
							</button>
						</div>
					</form>
				</div>
			</div>
		</div>
		<!-- akhir add jadwal -->

		<!-- add pengumuman -->
		<div
			v-if="showPengumumanModal"
			class="modal-backdrop"
		>
			<div class="modal-content">
				<div class="modal-header">
					<h5>{{ editMode ? 'Edit' : 'Tambah' }} Pengumuman</h5>
					<button @click="showPengumumanModal = false">&times;</button>
				</div>
				<div class="modal-body">
					<form @submit.prevent="savePengumuman">
						<div class="mb-3">
							<label class="form-label">Isi Pengumuman</label>
							<textarea
								v-model="pengumumanForm.isi"
								class="form-control"
								rows="3"
								required
							></textarea>
						</div>
						<div class="mb-3">
							<label class="form-label">Tanggal</label>
							<input
								v-model="pengumumanForm.tanggal"
								type="date"
								class="form-control"
								required
							/>
						</div>
						<div class="d-flex justify-content-end">
							<button
								type="button"
								class="btn btn-secondary me-2"
								@click="showPengumumanModal = false"
							>
								Batal
							</button>
							<button
								type="submit"
								class="btn btn-primary"
							>
								Simpan
							</button>
						</div>
					</form>
				</div>
			</div>
		</div>
		<!-- akhir add pengumuman -->

		<!-- footer -->
		<footer class="bg-dark text-white py-4">
			<div class="container text-center">
				<p class="mb-0">&copy; 2025 Dashboard. By Naufal Dzakwan</p>
			</div>
		</footer>
		<!-- footer akhir -->
	</body>
</template>

<style scoped>
/* Base Styles */
body {
	height: auto;
	min-height: 100vh;
	transition: background-color 0.3s ease, color 0.3s ease;
}

[data-bs-theme='dark'] body {
	background-color: #121212;
	color: #e6e6e6;
}

/* Jumbotron Styles */
.jumbotron {
	padding: 100px 0 0 0;
	margin-bottom: 0;
	transition: background-color 0.3s ease;
}

[data-bs-theme='light'] .jumbotron {
	background: linear-gradient(135deg, #ff894f 0%, #ff7043 100%) !important;
	color: white;
}

[data-bs-theme='dark'] .jumbotron {
	background: linear-gradient(135deg, #1a1a2e 0%, #16213e 100%) !important;
	color: white;
}

/* SVG Wave Styles */
.wave-svg {
	display: block;
	width: 100%;
	height: auto;
	line-height: 0;
	margin: 0;
	padding: 0;
	background-color: transparent;
}

.wave-svg path {
	transition: fill 0.3s ease;
}

[data-bs-theme='light'] .wave-svg path:nth-of-type(1) {
	fill: white;
}

[data-bs-theme='dark'] .wave-svg path:nth-of-type(1) {
	fill: #0f3460;
}

[data-bs-theme='light'] .wave-svg path:nth-of-type(2) {
	fill: #ff894f;
}

[data-bs-theme='dark'] .wave-svg path:nth-of-type(2) {
	fill: #16213e;
}

/* Section Backgrounds */
section {
	scroll-margin-top: 80px;
	position: relative;
	z-index: 2;
	transition: background-color 0.3s ease;
}

#jadwal {
	margin-top: -10px;
}

[data-bs-theme='light'] #jadwal {
	background: white;
}

[data-bs-theme='dark'] #jadwal {
	background: #121212;
}

#pengumuman {
	margin-top: -10px;
}

[data-bs-theme='light'] #pengumuman {
	background-color: #ff894f;
	color: white;
}

[data-bs-theme='dark'] #pengumuman {
	background-color: #16213e;
	color: #e6e6e6;
}

/* Card Styles */
.card {
	transition: transform 0.3s ease, background-color 0.3s ease, border-color 0.3s ease;
	box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
}

.card:hover {
	transform: translateY(-5px);
	box-shadow: 0 6px 12px rgba(0, 0, 0, 0.15);
}

[data-bs-theme='light'] .card {
	background-color: white;
	border-color: rgba(0, 0, 0, 0.125);
}

[data-bs-theme='dark'] .card {
	background-color: #1e1e1e;
	border-color: #2d2d2d;
	color: #e6e6e6;
	box-shadow: 0 4px 6px rgba(0, 0, 0, 0.3);
}

.card-header {
	transition: background-color 0.3s ease, color 0.3s ease;
}

[data-bs-theme='light'] .card-header {
	background: linear-gradient(135deg, #ffcb61 0%, #ff894f 100%) !important;
	color: black !important;
}

[data-bs-theme='dark'] .card-header {
	background: linear-gradient(135deg, #0f3460 0%, #16213e 100%) !important;
	color: white !important;
}

/* Text Colors */
[data-bs-theme='dark'] .text-muted {
	color: #b8b8b8 !important;
}

/* Badge Colors */
[data-bs-theme='dark'] .badge.bg-success {
	background-color: #2ea043 !important;
}

/* Modal Styles */
.modal-backdrop {
	position: fixed;
	top: 0;
	left: 0;
	width: 100%;
	height: 100%;
	background: rgba(0, 0, 0, 0.5);
	display: flex;
	justify-content: center;
	align-items: center;
	z-index: 1000;
	animation: fadeIn 0.3s;
}

@keyframes fadeIn {
	from {
		opacity: 0;
	}
	to {
		opacity: 1;
	}
}

.modal-content {
	transition: background-color 0.3s ease, color 0.3s ease;
	padding: 0;
	border-radius: 12px;
	width: 90%;
	max-width: 500px;
	max-height: 80vh;
	overflow-y: auto;
	box-shadow: 0 8px 32px rgba(0, 0, 0, 0.2);
}

.modal-header {
	display: flex;
	justify-content: space-between;
	align-items: center;
	padding: 1rem 1.5rem;
	border-bottom: 1px solid #eee;
	background: inherit;
	border-radius: 12px 12px 0 0;
}

.modal-header h5 {
	margin: 0;
	font-size: 1.25rem;
	font-weight: 600;
}

.modal-header button {
	background: none;
	border: none;
	font-size: 1.5rem;
	cursor: pointer;
	color: inherit;
	transition: color 0.2s;
}

.modal-header button:hover {
	color: #ff894f;
}

.modal-body {
	padding: 1.5rem;
}

[data-bs-theme='light'] .modal-content {
	background: white;
	color: black;
}

[data-bs-theme='dark'] .modal-content {
	background-color: #1a1a2e;
	color: white;
}

[data-bs-theme='dark'] .modal-header {
	border-bottom: 1px solid #2d2d2d;
}

[data-bs-theme='dark'] .form-control {
	background-color: #2a2a3a;
	border-color: #3a3a4a;
	color: white;
}

[data-bs-theme='dark'] .form-control:focus {
	background-color: #2a2a3a;
	color: white;
}

.modal-body .form-label {
	font-weight: 500;
}

.modal-body .btn {
	min-width: 100px;
}

/* Footer Styles */
footer {
	transition: background-color 0.3s ease;
}

[data-bs-theme='light'] footer {
	background-color: #343a40 !important;
}

[data-bs-theme='dark'] footer {
	background-color: #0a0a0a !important;
}

/* Utility Classes */
.mb-3 {
	margin-bottom: 1rem;
}

.d-flex {
	display: flex;
}

.justify-content-between {
	justify-content: space-between;
}

.align-items-center {
	align-items: center;
}

/* Navbar Fixes */
.navbar {
	transition: background-color 0.3s ease;
}

[data-bs-theme='dark'] .navbar {
	background-color: #1a1a2e !important;
}

[data-bs-theme='dark'] .navbar-light .navbar-nav .nav-link {
	color: #e6e6e6;
}

[data-bs-theme='dark'] .navbar-light .navbar-brand {
	color: #e6e6e6;
}

/* Theme Toggle Button */
#themeToggle {
	transition: all 0.3s ease;
}

[data-bs-theme='dark'] #themeToggle {
	color: #ffc107;
	border-color: #ffc107;
}

[data-bs-theme='dark'] #themeToggle:hover {
	background-color: #ffc107;
	color: black;
}

[data-bs-theme='dark'] .dropdown-menu {
	background-color: #1e1e1e;
	border-color: #2d2d2d;
}

[data-bs-theme='dark'] .dropdown-item {
	color: #e6e6e6;
}

[data-bs-theme='dark'] .dropdown-item:hover {
	background-color: #2d2d2d;
	color: white;
}
</style>
