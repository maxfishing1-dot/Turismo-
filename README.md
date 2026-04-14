# Go-Fishing-
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Go Fishing - Pescarias Oceânicas e Costeiras</title>
  <link rel="stylesheet" href="style.css" />
  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700;800&display=swap" rel="stylesheet" />
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css" />
</head>
<body>

<!-- SPLASH SCREEN -->
<div id="splash" class="splash">
  <div class="splash-content">
    <div class="splash-logo">
      <i class="fas fa-fish"></i>
    </div>
    <h1>Go Fishing</h1>
    <p>Sua aventura começa aqui</p>
    <div class="splash-waves">
      <div class="wave"></div>
      <div class="wave wave2"></div>
      <div class="wave wave3"></div>
    </div>
  </div>
</div>

<!-- AUTH SCREEN -->
<div id="authScreen" class="auth-screen hidden">
  <div class="auth-bg">
    <div class="auth-overlay">
      <div class="auth-box">
        <div class="auth-logo">
          <i class="fas fa-fish"></i>
          <span>Go Fishing</span>
        </div>
        <div class="auth-tabs">
          <button class="auth-tab active" onclick="switchAuth('login')">Entrar</button>
          <button class="auth-tab" onclick="switchAuth('register')">Cadastrar</button>
        </div>

        <!-- Login Form -->
        <div id="loginForm" class="auth-form">
          <h2>Bem-vindo de volta!</h2>
          <p class="auth-subtitle">Faça login para acessar suas pescarias</p>
          <div class="form-group">
            <label><i class="fas fa-envelope"></i> E-mail</label>
            <input type="email" id="loginEmail" placeholder="seu@email.com" />
          </div>
          <div class="form-group">
            <label><i class="fas fa-lock"></i> Senha</label>
            <input type="password" id="loginPass" placeholder="••••••••" />
          </div>
          <div class="auth-options">
            <label><input type="checkbox" /> Lembrar-me</label>
            <a href="#">Esqueci a senha</a>
          </div>
          <button class="btn-primary full" onclick="doLogin()">
            <i class="fas fa-sign-in-alt"></i> Entrar
          </button>
          <div class="auth-demo">
            <p>Demo rápido:</p>
            <button class="btn-demo" onclick="demoLogin('cliente')">👤 Entrar como Cliente</button>
            <button class="btn-demo" onclick="demoLogin('admin')">🛡️ Entrar como Admin</button>
          </div>
        </div>

        <!-- Register Form -->
        <div id="registerForm" class="auth-form hidden">
          <h2>Criar Conta</h2>
          <p class="auth-subtitle">Junte-se à maior comunidade de pesca</p>
          <div class="form-row">
            <div class="form-group">
              <label><i class="fas fa-user"></i> Nome</label>
              <input type="text" id="regNome" placeholder="Seu nome" />
            </div>
            <div class="form-group">
              <label><i class="fas fa-user"></i> Sobrenome</label>
              <input type="text" id="regSobrenome" placeholder="Sobrenome" />
            </div>
          </div>
          <div class="form-group">
            <label><i class="fas fa-envelope"></i> E-mail</label>
            <input type="email" id="regEmail" placeholder="seu@email.com" />
          </div>
          <div class="form-group">
            <label><i class="fas fa-phone"></i> Telefone / WhatsApp</label>
            <input type="tel" id="regTelefone" placeholder="(11) 99999-9999" />
          </div>
          <div class="form-group">
            <label><i class="fas fa-id-card"></i> CPF</label>
            <input type="text" id="regCpf" placeholder="000.000.000-00" />
          </div>
          <div class="form-group">
            <label><i class="fas fa-lock"></i> Senha</label>
            <input type="password" id="regPass" placeholder="Crie uma senha forte" />
          </div>
          <div class="form-group">
            <label><i class="fas fa-fish"></i> Tipo de Pescador</label>
            <select id="regTipo">
              <option value="amador">Pescador Amador</option>
              <option value="esportivo">Pescador Esportivo</option>
              <option value="profissional">Pescador Profissional</option>
            </select>
          </div>
          <button class="btn-primary full" onclick="doRegister()">
            <i class="fas fa-user-plus"></i> Criar Conta
          </button>
        </div>
      </div>
    </div>
  </div>
</div>

<!-- MAIN APP -->
<div id="mainApp" class="main-app hidden">

  <!-- SIDEBAR -->
  <nav class="sidebar" id="sidebar">
    <div class="sidebar-header">
      <div class="sidebar-logo">
        <i class="fas fa-fish"></i>
        <span>Go Fishing</span>
      </div>
      <button class="sidebar-close" onclick="toggleSidebar()"><i class="fas fa-times"></i></button>
    </div>

    <div class="user-mini">
      <div class="user-avatar-mini">
        <i class="fas fa-user-circle"></i>
      </div>
      <div>
        <span id="sidebarUserName">Pescador</span>
        <small id="sidebarUserRole">Cliente</small>
      </div>
    </div>

    <ul class="nav-menu">
      <li class="nav-item active" onclick="navigate('dashboard')">
        <i class="fas fa-home"></i><span>Dashboard</span>
      </li>
      <li class="nav-item" onclick="navigate('destinos')">
        <i class="fas fa-map-marked-alt"></i><span>Destinos de Pesca</span>
      </li>
      <li class="nav-item" onclick="navigate('previsao')">
        <i class="fas fa-cloud-sun"></i><span>Previsão do Tempo</span>
      </li>
      <li class="nav-item" onclick="navigate('reservas')">
        <i class="fas fa-calendar-check"></i><span>Minhas Reservas</span>
      </li>
      <li class="nav-item" onclick="navigate('grupos')">
        <i class="fas fa-users"></i><span>Grupos de Pesca</span>
      </li>
      <li class="nav-item" onclick="navigate('pagamentos')">
        <i class="fas fa-credit-card"></i><span>Pagamentos</span>
      </li>
      <li class="nav-item" onclick="navigate('perfil')">
        <i class="fas fa-user-cog"></i><span>Meu Perfil</span>
      </li>
      <!-- Admin only -->
      <li class="nav-item admin-only hidden" onclick="navigate('admin-clientes')">
        <i class="fas fa-users-cog"></i><span>Gerenciar Clientes</span>
      </li>
      <li class="nav-item admin-only hidden" onclick="navigate('admin-destinos')">
        <i class="fas fa-anchor"></i><span>Gerenciar Destinos</span>
      </li>
      <li class="nav-item admin-only hidden" onclick="navigate('admin-relatorios')">
        <i class="fas fa-chart-bar"></i><span>Relatórios</span>
      </li>
    </ul>

    <div class="sidebar-footer">
      <button class="btn-logout" onclick="doLogout()">
        <i class="fas fa-sign-out-alt"></i> Sair
      </button>
    </div>
  </nav>

  <!-- TOPBAR -->
  <div class="topbar">
    <button class="menu-toggle" onclick="toggleSidebar()">
      <i class="fas fa-bars"></i>
    </button>
    <div class="topbar-title" id="topbarTitle">Dashboard</div>
    <div class="topbar-right">
      <div class="notif-btn" onclick="toggleNotif()">
        <i class="fas fa-bell"></i>
        <span class="notif-badge">3</span>
      </div>
      <div class="topbar-user" onclick="navigate('perfil')">
        <i class="fas fa-user-circle"></i>
        <span id="topbarUserName">Pescador</span>
      </div>
    </div>
  </div>

  <!-- NOTIFICATIONS DROPDOWN -->
  <div class="notif-dropdown hidden" id="notifDropdown">
    <div class="notif-header"><strong>Notificações</strong> <span onclick="toggleNotif()" style="cursor:pointer">✕</span></div>
    <div class="notif-item unread">
      <i class="fas fa-calendar-check text-green"></i>
      <div>
        <strong>Reserva Confirmada!</strong>
        <p>Sua pescaria na Ilha de Buzios foi confirmada.</p>
        <small>2h atrás</small>
      </div>
    </div>
    <div class="notif-item unread">
      <i class="fas fa-cloud-sun text-blue"></i>
      <div>
        <strong>Previsão Atualizada</strong>
        <p>Condições favoráveis para sábado!</p>
        <small>5h atrás</small>
      </div>
    </div>
    <div class="notif-item">
      <i class="fas fa-users text-orange"></i>
      <div>
        <strong>Novo Grupo Formado</strong>
        <p>Grupo "Tubarões do Mar" foi criado.</p>
        <small>1 dia atrás</small>
      </div>
    </div>
  </div>

  <!-- PAGES -->
  <main class="main-content" id="mainContent">

    <!-- DASHBOARD PAGE -->
    <div id="page-dashboard" class="page active">
      <div class="page-header">
        <h1>🎣 Dashboard</h1>
        <p id="dashGreeting">Bom dia, Pescador!</p>
      </div>

      <!-- Stats Cards -->
      <div class="stats-grid">
        <div class="stat-card ocean">
          <div class="stat-icon"><i class="fas fa-calendar-check"></i></div>
          <div class="stat-info">
            <h3 id="statReservas">0</h3>
            <p>Minhas Reservas</p>
          </div>
        </div>
        <div class="stat-card green">
          <div class="stat-icon"><i class="fas fa-map-marked-alt"></i></div>
          <div class="stat-info">
            <h3>12</h3>
            <p>Destinos Disponíveis</p>
          </div>
        </div>
        <div class="stat-card blue">
          <div class="stat-icon"><i class="fas fa-users"></i></div>
          <div class="stat-info">
            <h3 id="statGrupos">0</h3>
            <p>Meus Grupos</p>
          </div>
        </div>
        <div class="stat-card orange">
          <div class="stat-icon"><i class="fas fa-fish"></i></div>
          <div class="stat-info">
            <h3 id="statPescarias">0</h3>
            <p>Pescarias Realizadas</p>
          </div>
        </div>
      </div>

      <!-- Weather Quick View -->
      <div class="section-title"><i class="fas fa-cloud-sun"></i> Condições Atuais do Mar</div>
      <div class="weather-quick" id="weatherQuick">
        <!-- filled by JS -->
      </div>

      <!-- Next Trips -->
      <div class="section-title"><i class="fas fa-calendar"></i> Próximas Pescarias</div>
      <div class="next-trips" id="nextTrips">
        <!-- filled by JS -->
      </div>

      <!-- Destinos em Destaque -->
      <div class="section-title"><i class="fas fa-star"></i> Destinos em Destaque</div>
      <div class="featured-dest" id="featuredDest">
        <!-- filled by JS -->
      </div>
    </div>

    <!-- DESTINOS PAGE -->
    <div id="page-destinos" class="page hidden">
      <div class="page-header">
        <h1>🗺️ Destinos de Pesca</h1>
        <p>Escolha seu próximo destino e embarque na aventura</p>
      </div>

      <div class="filter-bar">
        <div class="filter-group">
          <label>Tipo:</label>
          <select id="filterTipo" onchange="filterDestinos()">
            <option value="">Todos</option>
            <option value="oceanica">Oceânica</option>
            <option value="costeira">Costeira</option>
            <option value="estuario">Estuário</option>
          </select>
        </div>
        <div class="filter-group">
          <label>Preço até:</label>
          <select id="filterPreco" onchange="filterDestinos()">
            <option value="">Todos</option>
            <option value="500">R$ 500</option>
            <option value="1000">R$ 1.000</option>
            <option value="2000">R$ 2.000</option>
            <option value="5000">R$ 5.000</option>
          </select>
        </div>
        <div class="filter-group">
          <label>Estado:</label>
          <select id="filterEstado" onchange="filterDestinos()">
            <option value="">Todos</option>
            <option value="RJ">Rio de Janeiro</option>
            <option value="SP">São Paulo</option>
            <option value="SC">Santa Catarina</option>
            <option value="BA">Bahia</option>
            <option value="ES">Espírito Santo</option>
          </select>
        </div>
        <div class="search-bar">
          <i class="fas fa-search"></i>
          <input type="text" id="searchDestino" placeholder="Buscar destino..." oninput="filterDestinos()" />
        </div>
      </div>

      <div class="destinos-grid" id="destinosGrid">
        <!-- filled by JS -->
      </div>
    </div>

    <!-- PREVISÃO PAGE -->
    <div id="page-previsao" class="page hidden">
      <div class="page-header">
        <h1>🌊 Previsão do Tempo & Mar</h1>
        <p>Condições meteorológicas para suas pescarias</p>
      </div>

      <div class="weather-location-selector">
        <div class="form-group">
          <label><i class="fas fa-map-marker-alt"></i> Selecionar Destino</label>
          <select id="weatherDestinoSelect" onchange="loadWeatherForDestino()">
            <option value="">-- Escolha um destino --</option>
          </select>
        </div>
        <div class="form-group">
          <label><i class="fas fa-calendar"></i> Data</label>
          <input type="date" id="weatherDate" onchange="loadWeatherForDestino()" />
        </div>
      </div>

      <div id="weatherContent">
        <div class="weather-placeholder">
          <i class="fas fa-cloud-sun-rain"></i>
          <p>Selecione um destino para ver a previsão</p>
        </div>
      </div>
    </div>

    <!-- RESERVAS PAGE -->
    <div id="page-reservas" class="page hidden">
      <div class="page-header">
        <h1>📅 Minhas Reservas</h1>
        <p>Gerencie todas as suas pescarias agendadas</p>
        <button class="btn-primary" onclick="navigate('destinos')">
          <i class="fas fa-plus"></i> Nova Reserva
        </button>
      </div>

      <div class="tabs-bar">
        <button class="tab-btn active" onclick="filterReservas('todas')">Todas</button>
        <button class="tab-btn" onclick="filterReservas('pendente')">Pendentes</button>
        <button class="tab-btn" onclick="filterReservas('confirmada')">Confirmadas</button>
        <button class="tab-btn" onclick="filterReservas('concluida')">Concluídas</button>
        <button class="tab-btn" onclick="filterReservas('cancelada')">Canceladas</button>
      </div>

      <div class="reservas-list" id="reservasList">
        <!-- filled by JS -->
      </div>
    </div>

    <!-- GRUPOS PAGE -->
    <div id="page-grupos" class="page hidden">
      <div class="page-header">
        <h1>👥 Grupos de Pesca</h1>
        <p>Participe ou crie grupos para suas aventuras</p>
        <button class="btn-primary" onclick="showCreateGroup()">
          <i class="fas fa-plus"></i> Criar Grupo
        </button>
      </div>

      <div class="grupos-tabs">
        <button class="tab-btn active" onclick="filterGrupos('meus')">Meus Grupos</button>
        <button class="tab-btn" onclick="filterGrupos('abertos')">Grupos Abertos</button>
        <button class="tab-btn" onclick="filterGrupos('fechados')">Grupos Fechados</button>
      </div>

      <div class="grupos-grid" id="gruposGrid">
        <!-- filled by JS -->
      </div>
    </div>

    <!-- PAGAMENTOS PAGE -->
    <div id="page-pagamentos" class="page hidden">
      <div class="page-header">
        <h1>💳 Pagamentos</h1>
        <p>Histórico e métodos de pagamento</p>
      </div>

      <div class="payment-stats">
        <div class="pay-stat">
          <i class="fas fa-check-circle text-green"></i>
          <div>
            <h3 id="payPago">R$ 0,00</h3>
            <p>Total Pago</p>
          </div>
        </div>
        <div class="pay-stat">
          <i class="fas fa-clock text-orange"></i>
          <div>
            <h3 id="payPendente">R$ 0,00</h3>
            <p>Pendente</p>
          </div>
        </div>
        <div class="pay-stat">
          <i class="fas fa-calendar text-blue"></i>
          <div>
            <h3 id="payProximo">R$ 0,00</h3>
            <p>Próximo Vencimento</p>
          </div>
        </div>
      </div>

      <div class="section-title">Histórico de Transações</div>
      <div class="payment-list" id="paymentList">
        <!-- filled by JS -->
      </div>
    </div>

    <!-- PERFIL PAGE -->
    <div id="page-perfil" class="page hidden">
      <div class="page-header">
        <h1>👤 Meu Perfil</h1>
        <p>Gerencie suas informações pessoais</p>
      </div>

      <div class="profile-layout">
        <div class="profile-card">
          <div class="profile-avatar">
            <i class="fas fa-user-circle"></i>
            <button class="avatar-edit"><i class="fas fa-camera"></i></button>
          </div>
          <h2 id="profileName">Pescador</h2>
          <p id="profileRole" class="profile-role">Cliente</p>
          <div class="profile-badges">
            <span class="badge ocean"><i class="fas fa-fish"></i> Amador</span>
            <span class="badge green"><i class="fas fa-star"></i> Membro</span>
          </div>
          <div class="profile-stats">
            <div><strong id="psPescarias">0</strong><span>Pescarias</span></div>
            <div><strong id="psGrupos">0</strong><span>Grupos</span></div>
            <div><strong id="psPeixes">0</strong><span>Espécies</span></div>
          </div>
        </div>

        <div class="profile-form-area">
          <div class="card">
            <h3><i class="fas fa-user"></i> Dados Pessoais</h3>
            <div class="form-row">
              <div class="form-group">
                <label>Nome</label>
                <input type="text" id="pfNome" />
              </div>
              <div class="form-group">
                <label>Sobrenome</label>
                <input type="text" id="pfSobrenome" />
              </div>
            </div>
            <div class="form-row">
              <div class="form-group">
                <label>E-mail</label>
                <input type="email" id="pfEmail" />
              </div>
              <div class="form-group">
                <label>Telefone</label>
                <input type="tel" id="pfTelefone" />
              </div>
            </div>
            <div class="form-row">
              <div class="form-group">
                <label>CPF</label>
                <input type="text" id="pfCpf" />
              </div>
              <div class="form-group">
                <label>Data de Nascimento</label>
                <input type="date" id="pfNascimento" />
              </div>
            </div>
            <div class="form-group">
              <label>Endereço</label>
              <input type="text" id="pfEndereco" placeholder="Rua, número, bairro" />
            </div>
            <div class="form-row">
              <div class="form-group">
                <label>Cidade</label>
                <input type="text" id="pfCidade" />
              </div>
              <div class="form-group">
                <label>Estado</label>
                <select id="pfEstado">
                  <option>SP</option><option>RJ</option><option>SC</option>
                  <option>BA</option><option>ES</option><option>RS</option>
                </select>
              </div>
            </div>
            <div class="form-group">
              <label>Tipo de Pescador</label>
              <select id="pfTipo">
                <option value="amador">Pescador Amador</option>
                <option value="esportivo">Pescador Esportivo</option>
                <option value="profissional">Pescador Profissional</option>
              </select>
            </div>
            <div class="form-group">
              <label>Bio / Sobre mim</label>
              <textarea id="pfBio" rows="3" placeholder="Conte um pouco sobre você e suas experiências de pesca..."></textarea>
            </div>
            <button class="btn-primary" onclick="savePerfil()">
              <i class="fas fa-save"></i> Salvar Alterações
            </button>
          </div>

          <div class="card mt-20">
            <h3><i class="fas fa-lock"></i> Segurança</h3>
            <div class="form-group">
              <label>Senha Atual</label>

  
