<template>
  <div id="app">
    <!-- Pantalla de autenticación -->
    <div v-if="!isAuthenticated" class="auth-container">
      <div class="auth-card">
        <h2>Iniciar Sesión</h2>
        <form @submit.prevent="login">
          <div class="input-group">
            <input 
              v-model="username"
              type="text" 
              placeholder="Usuario" 
              required 
              maxlength="50"
            />
          </div>
          <div class="input-group">
            <input 
              v-model="password" 
              type="password" 
              placeholder="Contraseña" 
              required 
              maxlength="50"
            />
          </div>
          <button type="submit" class="btn-primary">Entrar</button>
        </form>
      </div>
    </div>

    <!-- Aplicación principal -->
    <div v-else class="main-app">
      <!-- Header -->
      <header class="header">
        <h1>ADMINISTRACIÓN DEL CENTRO COMERCIAL</h1>
        <div class="user-info">
          Bienvenido, {{ usuarioSesion ? usuarioSesion.nombre_completo : username }}
          <span v-if="usuarioSesion" class="user-rol">({{ usuarioSesion.rol }})</span>
        </div>
      </header>

      <!-- Layout principal -->
      <div class="main-layout">
        <!-- Menú lateral -->
        <nav class="sidebar" v-if="sidebarVisible">
          <ul class="menu-list">
            <!-- INGRESOS -->
            <li>
              <span class="menu-title">Ingresos</span>
              <ul class="submenu">
                <li
                  :class="{ 'menu-item-disabled': !puedeAccederOpcion('registro-ingresos') }"
                  @click="selectMenu('registro-ingresos')"
                >
                  <i class="icon">💰</i> Registro de Ingresos
                </li>
                <li
                  :class="{ 'menu-item-disabled': !puedeAccederOpcion('cierre-mes') }"
                  @click="selectMenu('cierre-mes')"
                >
                  <i class="icon">🔒</i> Cierre del Mes
                </li>
              </ul>
            </li>

            <!-- CONSULTAS Y REPORTES -->
            <li>
              <span class="menu-title">Consultas y Reportes</span>
              <ul class="submenu">
                <li
                  :class="{ 'menu-item-disabled': !puedeAccederOpcion('reporte-facturacion') }"
                  @click="selectMenu('reporte-facturacion')"
                >
                  <i class="icon">📊</i> Reporte de Facturación
                </li>
              </ul>
            </li>

            <!-- ADMINISTRACIÓN -->
            <li>
              <span class="menu-title">Administración</span>
              <ul class="submenu">
                <!-- i. Registro de Propietario del Sistema (antes Registro de Administradores) -->
                <li
                  :class="{ 'menu-item-disabled': !puedeAccederOpcion('registro-administradores') }"
                  @click="selectMenu('registro-administradores')"
                >
                  <i class="icon">👤</i> Registro de Propietario del Sistema
                </li>

                <!-- ii. Registro de un Centro Comercial -->
                <li
                  :class="{ 'menu-item-disabled': !puedeAccederOpcion('registro-centro-comercial') }"
                  @click="selectMenu('registro-centro-comercial')"
                >
                  <i class="icon">🏢</i> Registro de un Centro Comercial
                </li>

                <!-- iii. Registro de Locatarios -->
                <li
                  :class="{ 'menu-item-disabled': !puedeAccederOpcion('registro-locatarios') }"
                  @click="showLocatariosForm"
                >
                  <i class="icon">🏪</i> Registro de Locatarios
                </li>

                <!-- iv. Registro de Usuario -->
                <li
                  :class="{ 'menu-item-disabled': !puedeAccederOpcion('registro-usuario') }"
                  @click="selectMenu('registro-usuario')"
                >
                  <i class="icon">👥</i> Registro de Usuario
                </li>
              </ul>
            </li>
            
            <!-- PARAMETRIZACIÓN DEL SISTEMA -->
            <li>
              <span class="menu-title">Parametrización del Sistema</span>
              <ul class="submenu">
                <li
                  :class="{ 'menu-item-disabled': !puedeAccederOpcion('parametros-venta') }"
                  @click="selectMenu('parametros-venta')"
                >
                  <i class="icon">🧾</i> Parámetros de Venta
                </li>
                <li
                  :class="{ 'menu-item-disabled': !puedeAccederOpcion('parametros-seguridad') }"
                  @click="selectMenu('parametros-seguridad')"
                >
                  <i class="icon">🔐</i> Parámetros de Seguridad
                </li>
                <li
                  :class="{ 'menu-item-disabled': !puedeAccederOpcion('parametros-grupo') }"
                  @click="selectMenu('parametros-grupo')"
                >
                  <i class="icon">👥</i> Parámetros del Grupo
                </li>
                <li
                  :class="{ 'menu-item-disabled': !puedeAccederOpcion('parametros-centro-comercial') }"
                  @click="selectMenu('parametros-centro-comercial')"
                >
                  <i class="icon">🏬</i> Parámetros del Centro Comercial
                </li>
              </ul>
            </li>
                  
            <!-- SALIR -->
            <li
              :class="['menu-salir', { 'menu-item-disabled': !puedeAccederOpcion('salir') }]"
              @click="confirmarSalir"
            >
              <i class="icon">🚪</i> Salir
            </li>
          </ul>
        </nav>

        <!-- Contenido principal -->
        <main class="main-content">
          <!-- Formulario de Locatarios (solo cuando está activo) -->
          <div v-if="showLocatarios && !enPorcentajesArriendo" class="form-container">
            <div class="form-header">
              <h2>Registro de Locatarios</h2>
              <!-- <button @click="closeLocatariosForm" class="btn-secondary">Salir</button> -->
            </div>
            <form @submit.prevent="guardarLocatario" class="locatario-form">
              <div class="form-row">
                <div class="input-group">
                  <label>Número de Local</label>
                  <input 
                    v-model="locatario.numeroLocal" 
                    maxlength="10" 
                    required 
                  />
                </div>
                <div class="input-group">
                  <label>Nombre de la Empresa</label>
                  <input 
                    v-model="locatario.nombreEmpresa" 
                    maxlength="30" 
                    required 
                  />
                </div>
              </div>
              <div class="form-row">
                <div class="input-group">
                  <label>Nit del Locatario</label>
                  <input 
                    v-model="locatario.nitLocatario" 
                    maxlength="20" 
                    required 
                  />
                </div>
                <div class="input-group">
                  <label>Nombre de la Marca</label>
                  <select v-model="locatario.nombreMarca" :disabled="cargandoMarcas">
                    <option value="">Seleccionar...</option>
                    <option v-if="cargandoMarcas" disabled value="">
                      Cargando marcas...
                    </option>
                    <option
                      v-for="marca in marcas"
                      :key="marca._id"
                      :value="marca._id"
                    >
                      {{ marca.nombre_marca }}
                    </option>
                  </select>
                </div>
              </div>
              <div class="form-row">
                <div class="input-group">
                  <label>Segmento</label>
                  <select v-model="locatario.segmento" required :disabled="cargandoSegmentos">
                    <option value="">Seleccionar...</option>
                    <option v-if="cargandoSegmentos" disabled value="">
                      Cargando segmentos...
                    </option>
                    <option
                      v-for="segmento in segmentos"
                      :key="segmento._id"
                      :value="segmento._id"
                    >
                      {{ segmento.nombre_segmento }}
                    </option>
                  </select>
                </div>
              </div>
              <div class="form-row">
                <div class="input-group">
                  <label>Centro Comercial</label>
                  <select v-model="locatario.centroComercial" required :disabled="cargandoCentrosComercialesLocatario">
                    <option value="">Seleccionar...</option>
                    <option v-if="cargandoCentrosComercialesLocatario" disabled value="">
                      Cargando centros comerciales...
                    </option>
                    <option
                      v-for="centro in centrosComercialesLocatario"
                      :key="centro._id"
                      :value="centro._id"
                    >
                      {{ centro.nombre_cc }}
                    </option>
                  </select>
                </div>
              </div>
              <div class="form-row">
                <div class="input-group checkbox-group">
                  <label class="checkbox-label">
                    <input type="checkbox" v-model="locatario.activo" />
                    Activo
                  </label>
                </div>
              </div>

              <div class="form-actions">
                <button
                  type="button"
                  class="btn-primary"
                  @click="abrirPorcentajesArriendo"
                >
                  Porcentajes de Arriendo
                </button>
                <button type="submit" class="btn-primary">Guardar</button>
                <button type="button" @click="closeLocatariosForm" class="btn-secondary">
                  Cancelar
                </button>
              </div>
            </form>
          </div>

          <!-- Porcentajes de Arriendo -->
          <div v-else-if="showLocatarios && enPorcentajesArriendo" class="form-container">
            <div class="form-header">
              <h2>Porcentajes de Arriendo</h2>
            </div>
            <form @submit.prevent="guardarPorcentajesArriendo" class="locatario-form">
              <table class="porcentajes-table">
                <thead>
                  <tr>
                    <th>No.</th>
                    <th>% de Arriendo</th>
                    <th>Fecha de Inicio</th>
                    <th>Fecha de Fin</th>
                  </tr>
                </thead>
                <tbody>
                  <tr v-for="(fila, index) in porcentajesArriendo" :key="index">
                    <td>{{ index + 1 }}</td>
                    <td>
                      <input
                        type="number"
                        min="0"
                        max="100"
                        step="0.01"
                        v-model.number="fila.porcentaje"
                        placeholder="0"
                      />
                    </td>
                    <td>
                      <input
                        type="date"
                        v-model="fila.fechaInicio"
                      />
                    </td>
                    <td>
                      <input
                        type="date"
                        v-model="fila.fechaFin"
                      />
                    </td>
                  </tr>
                </tbody>
              </table>

              <div class="form-actions">
                <button type="submit" class="btn-primary">Guardar</button>
                <button
                  type="button"
                  class="btn-secondary"
                  @click="cancelarPorcentajesArriendo"
                >
                  Cancelar
                </button>
              </div>
            </form>   
          </div>

          <!-- Formulario de Registro de Usuario (solo cuando está activo) -->
          <div v-else-if="currentContent === 'registro-usuario'" class="form-container">
            <div class="form-header">
              <h2>Registro de Usuario</h2>
            </div>

            <form @submit.prevent="guardarUsuario" class="locatario-form">
              <div class="form-row">
                <div class="input-group">
                  <label>Correo electrónico</label>
                  <input
                    v-model="usuario.correo"
                    type="email"
                    maxlength="50"
                    required
                  />
                </div>
                <div class="input-group">
                  <label>Nombre completo</label>
                  <input
                    v-model="usuario.nombreCompleto"
                    type="text"
                    maxlength="50"
                    required
                  />
                </div> 
              </div>

              <div class="form-row">
                <div class="input-group">
                  <label>Tipo de Documento</label>
                  <select v-model="usuario.tipoDocumento" required :disabled="cargandoTiposDocumento">
                    <option value="">Seleccionar...</option>
                    <option v-if="cargandoTiposDocumento" disabled value="">
                      Cargando tipos de documento...
                    </option>
                    <option
                      v-for="td in tiposDocumento"
                      :key="td._id"
                      :value="td._id"
                    >
                      {{ td.nombre_tipo_documento || td.nombre }}
                    </option>
                  </select>
                </div>
                <div class="input-group">
                  <label>Número de Documento</label>
                  <input
                    v-model="usuario.numeroDocumento"
                    type="text"
                    maxlength="20"
                    required
                  />
                </div>
              </div>

              <div class="form-row">
                <div class="input-group">
                  <label>Teléfono</label>
                  <input
                    v-model="usuario.telefono"
                    type="tel"
                    maxlength="15"
                    required
                  />
                </div>
              </div>

              <div class="form-row">
                <div class="input-group">
                  <label>Rol</label>
                  <select v-model="usuario.rol" required>
                    <option value="">Seleccionar...</option>
                    <option value="usuario_registrador">Usuario Registrador</option>
                    <option value="administrador_centro_comercial">Administrador Centro Comercial</option>
                  </select>
                </div>
              </div>

              <div class="form-row">
                <div class="input-group">
                  <label>Tipo de Registrador</label>
                  <select v-model="tipoRegistrador" required>
                    <option value="">Seleccionar...</option>
                    <option value="Principal">Principal</option>
                    <option value="Secundario">Secundario</option>
                  </select>
                </div>
              </div>

              <!-- Campos condicionales basados en el rol -->
              <div v-if="usuario.rol === 'usuario_registrador'" class="form-row">
                <div class="input-group">
                  <label>Centro Comercial</label>
                  <select v-model="centroComercialSeleccionado" required :disabled="cargandoCentrosComerciales">
                    <option value="">Seleccionar...</option>
                    <option v-if="cargandoCentrosComerciales" disabled value="">
                      Cargando centros comerciales...
                    </option>
                    <option
                      v-for="cc in centrosComerciales"
                      :key="cc._id"
                      :value="cc._id"
                    >
                      {{ cc.nombre_cc || cc.nombre }}
                    </option>
                  </select>
                </div>
                <div class="input-group">
                  <label>Locatario</label>
                  <select v-model="locatarioSeleccionado" required :disabled="cargandoLocatarios">
                    <option value="">Seleccionar...</option>
                    <option v-if="cargandoLocatarios" disabled value="">
                      Cargando locatarios...
                    </option>
                    <option
                      v-for="loc in locatarios"
                      :key="loc._id"
                      :value="loc._id"
                    >
                      {{ loc.nombre_local }}
                    </option>
                  </select>
                </div>
              </div>

              <div v-if="usuario.rol === 'administrador_centro_comercial'" class="form-row">
                <div class="input-group">
                  <label>Centro Comercial</label>
                  <select v-model="centroComercialSeleccionado" required :disabled="cargandoCentrosComerciales">
                    <option value="">Seleccionar...</option>
                    <option v-if="cargandoCentrosComerciales" disabled value="">
                      Cargando centros comerciales...
                    </option>
                    <option
                      v-for="cc in centrosComerciales"
                      :key="cc._id"
                      :value="cc._id"
                    >
                      {{ cc.nombre_cc || cc.nombre }}
                    </option>
                  </select>
                </div>
              </div>

              <div class="form-row">
                <div class="input-group">
                  <label>Contraseña</label>
                  <input
                    v-model="usuario.contrasena"
                    type="password"
                    maxlength="30"
                    required
                  />
                </div>
                <div class="input-group">
                  <label>Repetir Contraseña</label>
                  <input
                    v-model="usuario.repetirContrasena"
                    type="password"
                    maxlength="30"
                    required
                  />
                </div>
              </div>

              <div class="form-row">
                <div class="input-group checkbox-group">
                  <!-- <label>Activo</label> -->
                  <label class="checkbox-label">
                    <input type="checkbox" v-model="usuario.activo" />
                    Activo
                  </label>
                </div>
              </div>  

              <div class="form-actions">
                <button type="submit" class="btn-primary">Guardar</button>
                <button type="button" @click="closeUsuarioForm" class="btn-secondary">
                  Cancelar
                </button>
              </div>
            </form>
          </div>

          <!-- Formulario de Registro de Propietario del Sistema -->
          <div v-else-if="currentContent === 'registro-administradores'" class="form-container">
            <div class="form-header">
              <h2>Registro de Propietario del Sistema</h2>
            </div>

            <form @submit.prevent="guardarPropietarioSistema" class="locatario-form">
              <div class="form-row">
                <div class="input-group">
                  <label>Correo electrónico</label>
                  <input
                    v-model="propietarioSistema.correo"
                    type="email"
                    maxlength="50"
                    required
                  />
                </div>
                <div class="input-group">
                  <label>Nombre completo</label>
                  <input
                    v-model="propietarioSistema.nombreCompleto"
                    type="text"
                    maxlength="50"
                    required
                  />
                </div>
              </div>

              <div class="form-row">
                <div class="input-group">
                  <label>Rol</label>
                  <select v-model="propietarioSistema.rol" required disabled>
                    <option value="propietario_sistema">Propietario del Sistema</option>
                  </select>
                </div>
              </div>

              <div class="form-row">
                <div class="input-group">
                  <label>Contraseña</label>
                  <input
                    v-model="propietarioSistema.contrasena"
                    type="password"
                    maxlength="30"
                    required
                  />
                </div>
                <div class="input-group">
                  <label>Repetir Contraseña</label>
                  <input
                    v-model="propietarioSistema.repetirContrasena"
                    type="password"
                    maxlength="30"
                    required
                  />
                </div>
              </div>

              <div class="form-row">
                <div class="input-group checkbox-group">
                  <label class="checkbox-label">
                    <input type="checkbox" v-model="propietarioSistema.activo" />
                    Activo
                  </label>
                </div>
              </div>

              <div class="form-actions">
                <button type="submit" class="btn-primary">Guardar</button>
                <button type="button" @click="closePropietarioSistemaForm" class="btn-secondary">
                  Cancelar
                </button>
              </div>
            </form>
          </div>
  
          <!-- NUEVO: Formulario Registro de Ingresos -->
          <div v-else-if="currentContent === 'registro-ingresos'" class="form-container">
            <div class="form-header">
              <h2>
                Registro de Ingresos - {{ getNombreMes(mesActual) }} {{ anioActual }}
              </h2>
              <div style="display: flex; gap: 10px; align-items: center;">
                <!-- Selector de mes (o fecha) -->
                <input
                  type="month"
                  v-model="mesSeleccionado"
                  @change="onCambioMes"
                  class="month-picker"
                />
              </div>
            </div>
            <form @submit.prevent="guardarIngresos" class="locatario-form">
              <div class="form-row" v-for="diaItem in ingresosDias" :key="diaItem.dia">
                <!-- Columna ingreso -->
                <div class="input-group">
                  <label>{{ getNombreMes(mesActual) }} {{ diaItem.dia }}</label>
                  <div class="ingreso-group">
                    <span class="currency-prefix">$</span>
                    <input
                      type="number"
                      min="0"
                      step="0.01"
                      v-model.number="diaItem.ingreso"
                      :disabled="diaItem.noTieneIngresos"
                      :class="{ 'input-disabled': diaItem.noTieneIngresos }"
                      placeholder="0"
                    />
                  </div>
                </div>

                <div class="input-group checkbox-group multi-checkbox">
                  <!-- Columna checkbox NO TIENE INGRESOS -->
                  <label class="checkbox-label">
                    <input
                      type="checkbox"
                      v-model="diaItem.noTieneIngresos"
                      @change="toggleNoIngresos(diaItem)"
                    />
                    No tiene ingresos
                  </label>
                  
                  <!-- NUEVO: checkbox Validado -->
                  <label class="checkbox-label">
                    <input
                      type="checkbox"
                      v-model="diaItem.validado"
                    />
                    Validado
                  </label>
                </div>
              </div>

              <!-- Botón Guardar debe estar dentro del form -->
              <div class="form-actions">
                <button
                  type="button"
                  class="btn-primary"
                  @click="validarTodosIngresos"
                >
                  Validar Todos
                </button>
                <button type="submit" class="btn-primary">Guardar</button>
                <button type="button" @click="cerrarRegistroIngresos" class="btn-secondary">
                  Cancelar
                </button>
              </div>
            </form>
          </div>

          <!-- NUEVO: Formulario Registro de un Centro Comercial -->
          <div v-else-if="currentContent === 'registro-centro-comercial'" class="form-container">
            <div class="form-header">
              <h2>Registro de un Centro Comercial</h2>
            </div>

            <form @submit.prevent="guardarCentroComercial" class="locatario-form">
              <div class="form-row">
                <div class="input-group">
                  <label>Nombre</label>
                  <input
                    v-model="centroComercial.nombre"
                    type="text"
                    maxlength="30"
                    required
                  />
                </div>
                <div class="input-group">
                  <label>Nit</label>
                  <input
                    v-model="centroComercial.nit"
                    type="text"
                    maxlength="20"
                    required
                  />
                </div>
              </div>

              <div class="form-row">
                <div class="input-group">
                  <label>Alias</label>
                  <input
                    v-model="centroComercial.alias"
                    type="text"
                    maxlength="30"
                  />
                </div>
                <div class="input-group">
                  <label>Web Site</label>
                  <input
                    v-model="centroComercial.webSite"
                    type="text"
                    maxlength="30"
                  />
                </div>
              </div>

              <div class="form-row">
                <div class="input-group">
                  <label>Dirección Principal</label>
                  <input
                    v-model="centroComercial.direccionPrincipal"
                    type="text"
                    maxlength="30"
                  />
                </div>
                <div class="input-group">
                  <label>Contacto Principal</label>
                  <input
                    v-model="centroComercial.contactoPrincipal"
                    type="text"
                    maxlength="30"
                  />
                </div>
              </div>

              <div class="form-row">
                <div class="input-group">
                  <label>Teléfono Principal</label>
                  <input
                    v-model="centroComercial.telefonoPrincipal"
                    type="text"
                    maxlength="10"
                  />
                </div>
                <div class="input-group">
                  <label>Correo Electrónico</label>
                  <input
                    v-model="centroComercial.correoElectronico"
                    type="email"
                    maxlength="100"
                  />
                </div>
              </div>

              <div class="form-row">
                <div class="input-group">
                  <label>Fecha de Inicio</label>
                  <input
                    type="date"
                    v-model="centroComercial.fechaInicio"
                    required
                  />
                </div>
                <div class="input-group">
                  <label>Fecha de Fin</label>
                  <input
                    type="date"
                    v-model="centroComercial.fechaFin"
                    required
                  />
                </div>
              </div>

              <div class="form-actions">
                <button type="submit" class="btn-primary">Guardar</button>
                <button
                  type="button"
                  @click="cerrarCentroComercial"
                  class="btn-secondary"
                >
                  Cancelar
                </button>
              </div>

              <div class="form-row">
                <div class="input-group checkbox-group">
                  <label class="checkbox-label">
                    <input type="checkbox" v-model="centroComercial.activo" />
                    Activo
                  </label>
                </div>
              </div>
            </form>
          </div>

          <!-- Parámetros de Venta -->
          <div v-else-if="currentContent === 'parametros-venta'" class="form-container">
            <div class="form-header">
              <h2>Parámetros de Venta</h2>
            </div>

            <form class="locatario-form">
              <div class="form-row">
                <div class="input-group">
                  <label>Categoría</label>
                  <select v-model="parametrosVenta.categoria" required>
                    <option value="">Seleccionar...</option>
                    <option value="Centro Comercial">Centro Comercial</option>
                    <option value="Grupo de Centros Comerciales">Grupo de Centros Comerciales</option>
                  </select>
                </div>

                <div class="input-group">
                  <label>Cuántos Centros Comerciales</label>
                  <input
                    type="number"
                    min="1"
                    max="50"
                    v-model.number="parametrosVenta.cantidadCentros"
                    required
                  />
                </div>
              </div>

              <div class="form-row">
                <div class="input-group">
                  <label>Comprador</label>
                  <input
                    type="text"
                    maxlength="50"
                    v-model="parametrosVenta.comprador"
                    required
                  />
                </div>
                <div class="input-group">
                  <label>Contrato</label>
                  <input
                    type="text"
                    maxlength="20"
                    v-model="parametrosVenta.contrato"
                    required
                  />
                </div>
              </div>

              <div class="form-row">
                <div class="input-group">
                  <label>Nit</label>
                  <input
                    type="text"
                    inputmode="numeric"
                    pattern="[0-9]*"
                    maxlength="20"
                    v-model="parametrosVenta.nit"
                    required
                  />
                </div>
                <div class="input-group">
                  <label>Descripción</label>
                  <input
                    type="text"
                    maxlength="50"
                    v-model="parametrosVenta.descripcion"
                  />
                </div>
              </div>

              <div class="form-row">
                <div class="input-group">
                  <label>Fecha Inicio de la Licencia</label>
                  <input
                    type="date"
                    v-model="parametrosVenta.fechaInicioLicencia"
                    required
                  />
                </div>
                <div class="input-group">
                  <label>Fecha Fin de la Licencia</label>
                  <input
                    type="date"
                    v-model="parametrosVenta.fechaFinLicencia"
                    required
                  />
                </div>
              </div>

              <div class="form-row">
                <div class="input-group">
                  <label>Fecha de Compra</label>
                  <input
                    type="date"
                    v-model="parametrosVenta.fechaCompra"
                    required
                  />
                </div>
                <div class="input-group">
                  <label>Nombre del administrador</label>
                  <input
                    type="text"
                    maxlength="50"
                    v-model="parametrosVenta.nombreAdministrador"
                    required
                  />
                </div>
              </div>

              <div class="form-row">
                <div class="input-group">
                  <label>Tipo de Administrador</label>
                  <select v-model="parametrosVenta.tipoAdministrador" required>
                    <option value="">Seleccionar...</option>
                    <option value="Especial">Especial</option>
                    <option value="Común">Común</option>
                  </select>
                </div>

                <div class="input-group">
                  <label>E-Mail del Administrador</label>
                  <input
                    type="email"
                    maxlength="50"
                    v-model="parametrosVenta.emailAdministrador"
                  />
                </div>
              </div>

              <div class="form-row">
                <div class="input-group">
                  <label>Contraseña Inicial</label>
                  <input
                    type="text"
                    maxlength="10"
                    v-model="parametrosVenta.contrasenaInicial"
                  />
                </div>

                <div class="input-group">
                  <label>Estado</label>
                  <select v-model="parametrosVenta.estado" required>
                    <option value="">Seleccionar...</option>
                    <option value="Activo">Activo</option>
                    <option value="Inactivo">Inactivo</option>
                  </select>
                </div>
              </div>

              <div class="form-actions">
                <button type="button" class="btn-secondary" @click="currentContent = null; sidebarVisible = true;">
                  Cancelar
                </button>
                <!-- Si luego conectas a API, aquí pones @click o @submit -->
                <button type="button" class="btn-primary">
                  Guardar
                </button>
              </div>
            </form>
          </div>

          <!-- Contenido por defecto -->
          <div v-else-if="currentContent" class="content-placeholder">
            <h3>{{ currentContent }}</h3>
            <p>Contenido de la sección en desarrollo...</p>
          </div>
        </main>
      </div>
    </div>
  </div>
</template>

<script>
const API_DOMAIN = 'https://registro-ventas-cc-api.vercel.app';
const SESSION_AUTH_KEYS = [
  'usuario._id',
  'usuario.rol',
  'usuario.nombre_completo',
  'usuario.correo',
  'centroComercial._id',
  'centroComercial.nombre_cc',
  'registrador._id',
  'registrador._nombre_completo',
  'token'
];

export default {
  name: 'App',
  data() {
    const hoy = new Date().toISOString().substring(0, 10);

    return {
      username: '',
      password: '',
      isAuthenticated: false,
      usuarioSesion: null,
      sidebarVisible: true, // La barra de menú visible
      showLocatarios: false,
      currentContent: null,
      locatario: {
        numeroLocal: '',
        nombreEmpresa: '',
        nitLocatario: '',
        nombreMarca: '',
        centroComercial: '',
        segmento: '',
        activo: true
      },
      segmentos: [],
      cargandoSegmentos: false,
      marcas: [],
      cargandoMarcas: false,
      centrosComercialesLocatario: [],
      cargandoCentrosComercialesLocatario: false,
      tipoRegistrador: '',
      centroComercialSeleccionado: '',
      locatarioSeleccionado: '',
      centrosComerciales: [],
      locatarios: [],
      cargandoCentrosComerciales: false,
      cargandoLocatarios: false,
      tiposDocumento: [],
      cargandoTiposDocumento: false,
      usuario: {
        nombreCompleto: '',
        correo: '',
        rol: '',
        tipoDocumento: '',
        numeroDocumento: '',
        telefono: '',
        contrasena: '',
        repetirContrasena: '',
        activo: true
      },
      propietarioSistema: {
        nombreCompleto: '',
        correo: '',
        rol: 'propietario_sistema',
        contrasena: '',
        repetirContrasena: '',
        activo: true
      },
      centroComercial: {
        nombre: '',
        nit: '',
        alias: '',
        webSite: '',
        direccionPrincipal: '',
        contactoPrincipal: '',
        telefonoPrincipal: '',
        correoElectronico: '',
        fechaInicio: '',
        fechaFin: '',
        activo: true
      },
      parametrosVenta: {
        categoria: '',
        cantidadCentros: 1,
        comprador: '',
        fechaInicioLicencia: hoy,
        fechaFinLicencia: hoy,
        contrato: '',
        nit: '',
        descripcion: '',
        fechaCompra: hoy,
        nombreAdministrador: '',
        tipoAdministrador: '',
        emailAdministrador: '',
        contrasenaInicial: '',
        estado: ''
      },      
      ingresosDias: [],                     
      anioActual: new Date().getFullYear(), // ← NUEVO (por si luego lo muestras)
      mesActual: new Date().getMonth(),  // ← NUEVO (1–12)
      mesSeleccionado: new Date().toISOString().substring(0, 7), // "yyyy-MM"

      enPorcentajesArriendo: false,
      porcentajesArriendo: Array.from({ length: 10 }, () => ({
        porcentaje: 0,
        fechaInicio: '',
        fechaFin: ''
      }))
    }    
  },
  methods: {
    obtenerRolActual() {
      return this.usuarioSesion?.rol || sessionStorage.getItem('usuario.rol') || '';
    },

    esPropietarioSistema() {
      const rol = this.obtenerRolActual();
      return rol === 'propietario_sistemas' || rol === 'propietario_sistema';
    },

    esUsuarioRegistrador() {
      return this.obtenerRolActual() === 'usuario_registrador';
    },

    esAdministradorCentroComercial() {
      return this.obtenerRolActual() === 'administrador_centro_comercial';
    },

    puedeAccederOpcion(opcion) {
      if (this.esPropietarioSistema()) {
        return [
          'registro-administradores',
          'registro-centro-comercial',
          'registro-locatarios',
          'registro-usuario',
          'parametros-venta',
          'parametros-seguridad',
          'parametros-grupo',
          'parametros-centro-comercial',
          'salir'
        ].includes(opcion);
      }

      if (this.esUsuarioRegistrador()) {
        return ['registro-ingresos', 'salir'].includes(opcion);
      }

      if (this.esAdministradorCentroComercial()) {
        return [
          'registro-ingresos',
          'cierre-mes',
          'reporte-facturacion',
          'registro-centro-comercial',
          'registro-locatarios',
          'registro-usuario',
          'parametros-seguridad',
          'parametros-grupo',
          'parametros-centro-comercial',
          'salir'
        ].includes(opcion);
      }

      if (!this.esPropietarioSistema()) {
        return true;
      }

      return false;
    },

    guardarSesionAutenticacion(data) {
      const usuario = data?.usuario || {};
      const centroComercial = data?.centroComercial || {};
      const registrador = data?.registrador || {};

      sessionStorage.setItem('token', data?.token || '');
      sessionStorage.setItem('usuario._id', usuario._id || usuario.id || '');
      sessionStorage.setItem('usuario.rol', usuario.rol || '');
      sessionStorage.setItem('usuario.nombre_completo', usuario.nombre_completo || '');
      sessionStorage.setItem('usuario.correo', usuario.correo || '');
      sessionStorage.setItem('centroComercial._id', centroComercial._id || '');
      sessionStorage.setItem('centroComercial.nombre_cc', centroComercial.nombre_cc || '');
      sessionStorage.setItem('registrador._id', registrador._id || '');
      sessionStorage.setItem(
        'registrador._nombre_completo',
        registrador._nombre_completo || registrador.nombre_completo || ''
      );
      sessionStorage.setItem('usuario', JSON.stringify(usuario));
      sessionStorage.setItem('centroComercial', JSON.stringify(centroComercial));
      sessionStorage.setItem('registrador', JSON.stringify(registrador));
      this.asegurarClavesSesionAutenticacion();
    },

    asegurarClavesSesionAutenticacion() {
      SESSION_AUTH_KEYS.forEach((key) => {
        if (sessionStorage.getItem(key) === null) {
          sessionStorage.setItem(key, '');
        }
      });
    },

    limpiarSesionAutenticacion() {
      [
        'token',
        'usuario',
        'usuario._id',
        'usuario.rol',
        'usuario.nombre_completo',
        'usuario.correo',
        'centroComercial',
        'centroComercial._id',
        'centroComercial.nombre_cc',
        'registrador',
        'registrador._id',
        'registrador._nombre_completo'
      ].forEach((key) => sessionStorage.removeItem(key));
    },

    restaurarSesionAutenticacion() {
      this.asegurarClavesSesionAutenticacion();

      const token = sessionStorage.getItem('token');
      const usuarioId = sessionStorage.getItem('usuario._id');
      const nombreCompleto = sessionStorage.getItem('usuario.nombre_completo');
      const rol = sessionStorage.getItem('usuario.rol');
      const correo = sessionStorage.getItem('usuario.correo');
      const usuarioGuardado = sessionStorage.getItem('usuario');

      if (!token || !usuarioId) {
        this.limpiarSesionAutenticacion();
        return;
      }

      try {
        this.usuarioSesion = usuarioGuardado
          ? JSON.parse(usuarioGuardado)
          : {
              _id: usuarioId,
              rol,
              nombre_completo: nombreCompleto,
              correo
            };
        this.username = nombreCompleto || this.usuarioSesion?.nombre_completo || '';
        this.isAuthenticated = true;
      } catch (error) {
        this.limpiarSesionAutenticacion();
        this.isAuthenticated = false;
      }
    },

    async login() {
      try {
        const response = await fetch(`${API_DOMAIN}/api/v1/login`, {
          method: 'POST',
          headers: {
            'Content-Type': 'application/json'
          },
          body: JSON.stringify({
            correo: this.username,
            clave: this.password
          })
        });

        if (!response.ok) {
          alert('Usuario o contraseña inválida.');
          return;
        }

        const data = await response.json();
        // Se asume estructura: { resultado: true/false, token: '...', usuario: {...} }

        if (data.resultado === true) {
          this.guardarSesionAutenticacion(data);
          this.usuarioSesion = data.usuario || null;
          this.username = data.usuario?.nombre_completo || '';
          // Permitir ingresar a la aplicación
          this.isAuthenticated = true;
          this.sidebarVisible = true;
        } else {
          alert('Usuario o contraseña inválida.');
          this.isAuthenticated = false;
        }
      } catch (error) {
        console.error('Error en login:', error);
        alert('Usuario o contraseña inválida.');
        this.isAuthenticated = false;
      }
    },

    selectMenu(content) {
      if (!this.puedeAccederOpcion(content)) {
        return;
      }

      this.currentContent = content;
      this.showLocatarios = false;
      this.sidebarVisible = false; // ocultar menú al entrar a cualquier opción

      if (content === 'registro-ingresos') {
        this.generarDiasIngresos(); // ← NUEVO: crear lista de días del mes
      }

      if (content === 'registro-centro-comercial') {
        const hoy = new Date().toISOString().substring(0, 10); // yyyy-mm-dd [web:57][web:100]
        this.centroComercial = {
          nombre: '',
          nit: '',
          alias: '',
          webSite: '',
          direccionPrincipal: '',
          contactoPrincipal: '',
          telefonoPrincipal: '',
          correoElectronico: '',
          fechaInicio: hoy,
          fechaFin: hoy,
          activo: true
        };
      }

      if (content === 'registro-usuario') {
        // Resetear formulario
        this.usuario = {
          nombreCompleto: '',
          correo: '',
          rol: '',
          tipoDocumento: '',
          numeroDocumento: '',
          telefono: '',
          contrasena: '',
          repetirContrasena: '',
          activo: true
        };
        this.tipoRegistrador = '';
        this.centroComercialSeleccionado = '';
        this.locatarioSeleccionado = '';
        // Cargar listas
        this.cargarCentrosComerciales();
        this.cargarLocatarios();
        this.cargarTiposDocumento();
      }

      if (content === 'registro-administradores') {
        this.propietarioSistema = {
          nombreCompleto: '',
          correo: '',
          rol: 'propietario_sistema',
          contrasena: '',
          repetirContrasena: '',
          activo: true
        };
      }
    },
   
    generarDiasIngresos() {
      const year = this.anioActual;
      const month = this.mesActual; // 0–11

      const daysInMonth = new Date(year, month + 1, 0).getDate();

      this.ingresosDias = [];

      for (let dia = 1; dia <= daysInMonth; dia++) {
        this.ingresosDias.push({
          dia,
          ingreso: '',
          noTieneIngresos: false,
          validado: false 
        });
      }
    },

    getNombreMes(mesIndex) {
      const nombres = [
        'Enero', 'Febrero', 'Marzo', 'Abril', 'Mayo', 'Junio',
        'Julio', 'Agosto', 'Septiembre', 'Octubre', 'Noviembre', 'Diciembre'
      ];
      return nombres[mesIndex];
    },

    toggleNoIngresos(diaItem) {
      if (diaItem.noTieneIngresos) {
        diaItem.ingreso = ''; // limpia el valor si marca que no tiene ingresos
      }
    },

    guardarIngresos() {
      alert('Ingresos guardados.');
      console.log('Ingresos del mes:', this.ingresosDias);
      this.cerrarRegistroIngresos();
    },

    cerrarRegistroIngresos() {
      this.currentContent = null;
      this.sidebarVisible = true; // volver a mostrar el menú
    },

    onCambioMes() {
      // mesSeleccionado tiene formato "yyyy-MM"
      if (!this.mesSeleccionado) return;
      const [yearStr, monthStr] = this.mesSeleccionado.split('-');
      const year = parseInt(yearStr, 10);
      const month = parseInt(monthStr, 10) - 1; // 0–11

      if (!isNaN(year) && !isNaN(month)) {
        this.anioActual = year;
        this.mesActual = month;
        this.generarDiasIngresos();
      }
    },

    closeUsuarioForm() {
      this.currentContent = null;
      this.sidebarVisible = true; // volver a mostrar el menú
      // limpiar formulario si quieres:
      this.usuario = {
        nombreCompleto: '',
        correo: '',
        rol: '',
        tipoDocumento: '',
        numeroDocumento: '',
        telefono: '',
        contrasena: '',
        repetirContrasena: '',
        activo: true
      };
      this.tipoRegistrador = '';
      this.centroComercialSeleccionado = '';
      this.locatarioSeleccionado = '';
    },

    closePropietarioSistemaForm() {
      this.currentContent = null;
      this.sidebarVisible = true;
      this.propietarioSistema = {
        nombreCompleto: '',
        correo: '',
        rol: 'propietario_sistema',
        contrasena: '',
        repetirContrasena: '',
        activo: true
      };
    },

    async guardarPropietarioSistema() {
      if (!this.propietarioSistema.nombreCompleto ||
          !this.propietarioSistema.correo ||
          !this.propietarioSistema.contrasena ||
          !this.propietarioSistema.repetirContrasena) {
        alert('Por favor complete todos los campos requeridos.');
        return;
      }

      if (this.propietarioSistema.contrasena !== this.propietarioSistema.repetirContrasena) {
        alert('Las contraseñas no coinciden.');
        return;
      }

      const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
      if (!emailRegex.test(this.propietarioSistema.correo)) {
        alert('Ingrese un correo electrónico válido.');
        return;
      }

      const usuarioRegistroId = (sessionStorage.getItem('usuario._id') || '').trim();

      if (!usuarioRegistroId) {
        alert('No se encontró usuario._id en sessionStorage para registrar la operación.');
        return;
      }

      try {
        const token = sessionStorage.getItem('token') || '';
        const bodyRegistrar = {
          nombre_completo: this.propietarioSistema.nombreCompleto || '',
          correo: this.propietarioSistema.correo || '',
          clave: this.propietarioSistema.contrasena || '',
          rol: 'propietario_sistema',
          estado: this.propietarioSistema.activo ? 'activo' : 'inactivo',
          usuario_registro: usuarioRegistroId
        };

        const response = await fetch(`${API_DOMAIN}/api/v1/registrar`, {
          method: 'POST',
          headers: {
            'Content-Type': 'application/json',
            Authorization: `Bearer ${token}`
          },
          body: JSON.stringify(bodyRegistrar)
        });

        const data = await response.json().catch(() => null);

        if (!response.ok) {
          alert(data && data.mensaje ? data.mensaje : 'Error al registrar el propietario del sistema.');
          return;
        }

        alert('Propietario del sistema guardado exitosamente.');
        this.closePropietarioSistemaForm();
      } catch (error) {
        console.error('Error en registro de propietario del sistema:', error);
        alert('Error de comunicación con el servidor.');
      }
    },

    getUsuarioActualId() {
      const usuario = this.usuarioSesion;
      const usuarioSesionPlano = sessionStorage.getItem('usuario._id') || '';
      const usuarioGuardado = sessionStorage.getItem('usuario');
      let usuarioDesdeStorage = '';

      if (usuarioGuardado) {
        try {
          const usuarioParseado = JSON.parse(usuarioGuardado);
          usuarioDesdeStorage =
            usuarioParseado?._id ||
            usuarioParseado?.id ||
            usuarioParseado?.usuario_id ||
            usuarioParseado?.usuarioId ||
            '';
        } catch (error) {
          usuarioDesdeStorage = '';
        }
      }

      let usuarioDesdeToken = '';
      const token = sessionStorage.getItem('token') || '';
      if (token && token.split('.').length === 3) {
        try {
          const payload = JSON.parse(atob(token.split('.')[1]));
          usuarioDesdeToken = payload?.id || payload?._id || payload?.uid || '';
        } catch (error) {
          usuarioDesdeToken = '';
        }
      }

      return (
        usuario?._id ||
        usuario?.id ||
        usuario?.usuario_id ||
        usuario?.usuarioId ||
        usuario?.uid ||
        usuarioSesionPlano ||
        usuarioDesdeStorage ||
        usuarioDesdeToken ||
        ''
      );
    },

    getCentroComercialContexto() {
      if (this.centroComercialSeleccionado) {
        return this.centroComercialSeleccionado;
      }

      const usuario = this.usuarioSesion;
      if (!usuario) return '';

      return (
        usuario.centro_comercial ||
        usuario.centroComercial ||
        usuario.centro_comercial_id ||
        usuario.centroComercialId ||
        ''
      );
    },

    getEstadoDesdeActivo(activo) {
      return activo ? 'activo' : 'inactivo';
    },

    async guardarUsuario() {
      if (!this.validarUsuario()) {
        return;
      }

      // Validaciones adicionales para los nuevos campos
      if (!this.tipoRegistrador) {
        alert('Por favor seleccione el tipo de registrador.');
        return;
      }

      if (this.usuario.rol === 'usuario_registrador') {
        if (!this.centroComercialSeleccionado || !this.locatarioSeleccionado) {
          alert('Por favor seleccione centro comercial y locatario.');
          return;
        }
      } else if (this.usuario.rol === 'administrador_centro_comercial') {
        if (!this.centroComercialSeleccionado) {
          alert('Por favor seleccione centro comercial.');
          return;
        }
      }

      // Para usuario registrador, usar valor de respaldo si no hay selección explícita.
      const locatarioFallbackId =
        this.locatarioSeleccionado ||
        (this.locatarios.length ? this.locatarios[0]._id : '') ||
        '000000000000000000000000';

      const locatarioPayload =
        this.usuario.rol === 'administrador_centro_comercial'
          ? ''
          : (this.locatarioSeleccionado || locatarioFallbackId);
      const usuarioRegistroId = (sessionStorage.getItem('usuario._id') || '').trim();
      const estadoUsuario = this.getEstadoDesdeActivo(this.usuario.activo);

      if (!usuarioRegistroId) {
        alert('No se pudo identificar el usuario en sesión para registrar la operación.');
        return;
      }

      try {
        const token = sessionStorage.getItem('token') || '';

        // 1. PRIMERA API: POST a /api/v1/registrador
        const bodyRegistrador = {
          nombre_completo: this.usuario.nombreCompleto || '',
          tipo_documento: this.usuario.tipoDocumento || '',
          numero_documento: this.usuario.numeroDocumento || '',
          telefono: this.usuario.telefono || '',
          correo: this.usuario.correo || '',
          tipo_registrador: this.tipoRegistrador || '',
          estado: estadoUsuario,
          usuario_registro: usuarioRegistroId,
          centro_comercial: this.centroComercialSeleccionado || '',
          locatario: locatarioPayload
        };

        console.log('Enviando a /api/v1/registrador:', bodyRegistrador);

        const responseRegistrador = await fetch(`${API_DOMAIN}/api/v1/registrador`, {
          method: 'POST',
          headers: {
            'Content-Type': 'application/json',
            Authorization: `Bearer ${token}`
          },
          body: JSON.stringify(bodyRegistrador)
        });

        console.log('HTTP status registrador:', responseRegistrador.status);
        const dataRegistrador = await responseRegistrador.json().catch(() => null);
        console.log('Respuesta registrador:', dataRegistrador);

        if (!responseRegistrador.ok) {
          alert(dataRegistrador && dataRegistrador.mensaje ? dataRegistrador.mensaje : 'Error al guardar el registrador.');
          return;
        }

        // 2. SEGUNDA API: POST a /api/v1/registrar
        const bodyRegistrar = {
          nombre_completo: this.usuario.nombreCompleto || '',
          correo: this.usuario.correo || '',
          clave: this.usuario.contrasena || '',
          rol: this.usuario.rol || '',
          estado: estadoUsuario,
          usuario_registro: usuarioRegistroId,
          // Usar la misma regla para ambos endpoints para evitar required/cast.
          locatario: locatarioPayload
        };

        console.log('Enviando a /api/v1/registrar:', bodyRegistrar);

        const responseRegistrar = await fetch(`${API_DOMAIN}/api/v1/registrar`, {
          method: 'POST',
          headers: {
            'Content-Type': 'application/json',
            Authorization: `Bearer ${token}`
          },
          body: JSON.stringify(bodyRegistrar)
        });

        console.log('HTTP status registrar:', responseRegistrar.status);
        const dataRegistrar = await responseRegistrar.json().catch(() => null);
        console.log('Respuesta registrar:', dataRegistrar);

        if (!responseRegistrar.ok) {
          alert(dataRegistrar && dataRegistrar.mensaje ? dataRegistrar.mensaje : 'Error al registrar el usuario.');
          return;
        }

        alert('Usuario guardado exitosamente.');
        this.closeUsuarioForm();
      } catch (error) {
        console.error('Error en fetch:', error);
        alert('Error de comunicación con el servidor.');
      }
    },

    validarUsuario() {
      // Validar campos mínimos
      if (!this.usuario.nombreCompleto ||
          !this.usuario.correo ||
          !this.usuario.rol ||
          !this.usuario.tipoDocumento ||
          !this.usuario.numeroDocumento ||
          !this.usuario.telefono ||
          !this.usuario.contrasena ||
          !this.usuario.repetirContrasena) {
        alert('Por favor complete todos los campos requeridos');
        return false;
      }

      // Validar que las contraseñas coincidan
      if (this.usuario.contrasena !== this.usuario.repetirContrasena) {
        alert('Las contraseñas no coinciden');
        return false;
      }

      // Validación simple de formato de correo (además de type="email")
      const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
      if (!emailRegex.test(this.usuario.correo)) {
        alert('Ingrese un correo electrónico válido');
        return false;
      }

      return true;
    },

    async cargarCentrosComerciales() {
      this.cargandoCentrosComerciales = true;
      try {
        const token = sessionStorage.getItem('token') || '';
        const response = await fetch(`${API_DOMAIN}/api/v1/centroComerciales`, {
          method: 'GET',
          headers: {
            'Content-Type': 'application/json',
            Authorization: `Bearer ${token}`
          }
        });

        if (!response.ok) {
          console.error('Error al cargar centros comerciales:', response.status);
          if (response.status === 401) {
            alert('No autorizado. Inicia sesión nuevamente.');
          }
          this.centrosComerciales = [];
          return;
        }

        const data = await response.json().catch(() => null);
        if (!data) {
          this.centrosComerciales = [];
          return;
        }

        let items = [];
        if (Array.isArray(data)) {
          items = data;
        } else if (data.centrosComerciales) {
          items = data.centrosComerciales;
        } else if (data.data) {
          items = data.data;
        } else {
          items = [];
        }

        this.centrosComerciales = items.map(item => ({
          _id: item._id || item.id,
          nombre_cc: item.nombre_cc || item.nombre || item.nombreCentroComercial || ''
        }));
      } catch (error) {
        console.error('Error al cargar centros comerciales:', error);
        this.centrosComerciales = [];
      } finally {
        this.cargandoCentrosComerciales = false;
      }
    },

    async cargarLocatarios() {
      this.cargandoLocatarios = true;
      try {
        const token = sessionStorage.getItem('token') || '';
        const response = await fetch(`${API_DOMAIN}/api/v1/locatarios`, {
          method: 'GET',
          headers: {
            'Content-Type': 'application/json',
            Authorization: `Bearer ${token}`
          }
        });

        if (!response.ok) {
          console.error('Error al cargar locatarios:', response.status);
          if (response.status === 401) {
            alert('No autorizado. Inicia sesión nuevamente.');
          }
          this.locatarios = [];
          return;
        }

        const data = await response.json().catch(() => null);
        if (!data) {
          this.locatarios = [];
          return;
        }

        let items = [];
        if (Array.isArray(data)) {
          items = data;
        } else if (data.locatarios) {
          items = data.locatarios;
        } else if (data.data) {
          items = data.data;
        } else {
          items = [];
        }

        this.locatarios = items.map(item => ({
          _id: item._id || item.id,
          nombre_local: item.nombre_local || item.nombreLocal || item.nombre || ''
        }));
      } catch (error) {
        console.error('Error al cargar locatarios:', error);
        this.locatarios = [];
      } finally {
        this.cargandoLocatarios = false;
      }
    },

    async cargarTiposDocumento() {
      this.cargandoTiposDocumento = true;
      try {
        const token = sessionStorage.getItem('token') || '';
        const response = await fetch(`${API_DOMAIN}/api/v1/tipoDocumentos`, {
          method: 'GET',
          headers: {
            'Content-Type': 'application/json',
            Authorization: `Bearer ${token}`
          }
        });

        if (!response.ok) {
          console.error('Error al cargar tipos de documento:', response.status);
          if (response.status === 401) {
            alert('No autorizado. Inicia sesión nuevamente.');
          }
          this.tiposDocumento = [];
          return;
        }

        const data = await response.json().catch(() => null);
        if (!data) {
          this.tiposDocumento = [];
          return;
        }

        let items = [];
        if (Array.isArray(data)) {
          items = data;
        } else if (data.tipoDocumentos) {
          items = data.tipoDocumentos;
        } else if (data.data) {
          items = data.data;
        } else {
          items = [];
        }

        this.tiposDocumento = items.map(item => ({
          _id: item._id || item.id,
          nombre_tipo_documento: item.nombre_tipo_documento || item.nombre || ''
        }));
      } catch (error) {
        console.error('Error al cargar tipos de documento:', error);
        this.tiposDocumento = [];
      } finally {
        this.cargandoTiposDocumento = false;
      }
    },

    async showLocatariosForm() {
      if (!this.puedeAccederOpcion('registro-locatarios')) {
        return;
      }

      this.showLocatarios = true;
      this.currentContent = null;
      this.sidebarVisible = false; // ← OCULTA MENÚ
      // Resetear formulario
      this.locatario = {
        numeroLocal: '',
        nombreEmpresa: '',
        nitLocatario: '',
        nombreMarca: '',
        centroComercial: '',
        segmento: '',
        activo: true
      };
      await Promise.all([
        this.cargarSegmentos(),
        this.cargarMarcas(),
        this.cargarCentrosComercialesLocatario()
      ]);
    },

    closeLocatariosForm() {
      this.showLocatarios = false;
      this.currentContent = null;
      this.sidebarVisible = true; // ← VUELVE A MOSTRAR MENÚ
    },

    async cargarSegmentos() {
      this.cargandoSegmentos = true;
      try {
        const token = sessionStorage.getItem('token') || '';
        const response = await fetch(`${API_DOMAIN}/api/v1/segmentos`, {
          method: 'GET',
          headers: {
            'Content-Type': 'application/json',
            Authorization: `Bearer ${token}`
          }
        });

        if (!response.ok) {
          console.error('Error al cargar segmentos:', response.status);
          if (response.status === 401) {
            alert('No autorizado. Inicia sesión nuevamente para cargar los segmentos.');
          }
          this.segmentos = [];
          return;
        }

        const data = await response.json().catch(() => null);
        if (!data) {
          this.segmentos = [];
          return;
        }

        if (Array.isArray(data)) {
          this.segmentos = data;
        } else if (data.segmentos) {
          this.segmentos = data.segmentos;
        } else if (data.data) {
          this.segmentos = data.data;
        } else {
          this.segmentos = [];
        }
      } catch (error) {
        console.error('Error al cargar segmentos:', error);
        this.segmentos = [];
      } finally {
        this.cargandoSegmentos = false;
      }
    },

    async cargarMarcas() {
      this.cargandoMarcas = true;
      try {
        const token = sessionStorage.getItem('token') || '';
        const response = await fetch(`${API_DOMAIN}/api/v1/marcas`, {
          method: 'GET',
          headers: {
            'Content-Type': 'application/json',
            Authorization: `Bearer ${token}`
          }
        });

        if (!response.ok) {
          console.error('Error al cargar marcas:', response.status);
          if (response.status === 401) {
            alert('No autorizado. Inicia sesión nuevamente para cargar las marcas.');
          }
          this.marcas = [];
          return;
        }

        const data = await response.json().catch(() => null);
        if (!data) {
          this.marcas = [];
          return;
        }

        let items = [];
        if (Array.isArray(data)) {
          items = data;
        } else if (data.marcas) {
          items = data.marcas;
        } else if (data.data) {
          items = data.data;
        } else {
          items = [];
        }

        this.marcas = items.map((item) => ({
          _id: item._id || item.id || '',
          nombre_marca: item.nombre_marca || item.nombre || ''
        })).filter((item) => item._id && item.nombre_marca);
      } catch (error) {
        console.error('Error al cargar marcas:', error);
        this.marcas = [];
      } finally {
        this.cargandoMarcas = false;
      }
    },

    async cargarCentrosComercialesLocatario() {
      this.cargandoCentrosComercialesLocatario = true;
      try {
        const token = sessionStorage.getItem('token') || '';
        const response = await fetch(`${API_DOMAIN}/api/v1/centroComerciales`, {
          method: 'GET',
          headers: {
            'Content-Type': 'application/json',
            Authorization: `Bearer ${token}`
          }
        });

        if (!response.ok) {
          console.error('Error al cargar centros comerciales para locatario:', response.status);
          if (response.status === 401) {
            alert('No autorizado. Inicia sesión nuevamente para cargar los centros comerciales.');
          }
          this.centrosComercialesLocatario = [];
          return;
        }

        const data = await response.json().catch(() => null);
        if (!data) {
          this.centrosComercialesLocatario = [];
          return;
        }

        let items = [];
        if (Array.isArray(data)) {
          items = data;
        } else if (data.centroComerciales) {
          items = data.centroComerciales;
        } else if (data.data) {
          items = data.data;
        } else {
          items = [];
        }

        this.centrosComercialesLocatario = items
          .map((item) => ({
            _id: item._id || item.id || '',
            nombre_cc: item.nombre_cc || item.nombre || item.nombre_marca || ''
          }))
          .filter((item) => item._id && item.nombre_cc);
      } catch (error) {
        console.error('Error al cargar centros comerciales para locatario:', error);
        this.centrosComercialesLocatario = [];
      } finally {
        this.cargandoCentrosComercialesLocatario = false;
      }
    },

    async guardarLocatario() {
      // Validación mínima previa, puedes ampliarla si quieres
      if (!this.locatario.numeroLocal || !this.locatario.nombreEmpresa || !this.locatario.nitLocatario) {
        alert('Por favor complete al menos Local, Nombre de la Empresa y Nit.');
        return;
      }

      if (!this.locatario.segmento) {
        alert('Por favor seleccione un segmento.');
        return;
      }

      const usuarioRegistroId = (sessionStorage.getItem('usuario._id') || '').trim();
      const centroComercialContexto = this.locatario.centroComercial || this.getCentroComercialContexto();

      if (!usuarioRegistroId) {
        alert('No se pudo identificar el usuario en sesión para registrar la operación.');
        return;
      }

      if (!centroComercialContexto) {
        alert('No se encontró un centro comercial asociado para registrar el locatario.');
        return;
      }

      try {
        const response = await fetch(`${API_DOMAIN}/api/v1/locatario`, {
          method: 'POST',
          headers: {
            'Content-Type': 'application/json',
            Authorization: `Bearer ${sessionStorage.getItem('token') || ''}`
          },
          body: JSON.stringify({
            local: this.locatario.numeroLocal,
            nombre_local: this.locatario.nombreEmpresa,
            nit_local: this.locatario.nitLocatario,
            marca: this.locatario.nombreMarca || '',
            segmento: this.locatario.segmento,
            usuario_registro: usuarioRegistroId,
            centro_comercial: centroComercialContexto
          })
        });

        console.log('HTTP status locatario:', response.status);
        const data = await response.json().catch(() => null);
        console.log('Respuesta API locatario:', data);

        if (!response.ok || !data) {
          alert(data && data.mensaje ? data.mensaje : 'Error al guardar un Locatario.');
          return;
        }

        if (data.resultado === true) {
          alert('Locatario guardado.');
          this.closeLocatariosForm();
        } else {
          alert(data.mensaje || 'Error al guardar un Locatario.');
        }
      } catch (error) {
        console.error('Error al guardar Locatario:', error);
        alert('Error al guardar un Locatario.');
      }
    },
   
    async guardarCentroComercial() {
      // Validación para campos obligatorios
      if (!this.centroComercial.nombre || !this.centroComercial.nit) {
        alert('Por favor complete los campos obligatorios (Nombre y Nit).');
        return;
      }

      if (!this.centroComercial.direccionPrincipal) {
        alert('Por favor ingrese la dirección del centro comercial.');
        return;
      }

      if (!this.centroComercial.telefonoPrincipal) {
        alert('Por favor ingrese el teléfono del contacto principal.');
        return;
      }

      const usuarioRegistroId = (sessionStorage.getItem('usuario._id') || '').trim();
      if (!usuarioRegistroId) {
        alert('No se pudo identificar el usuario en sesión para registrar la operación.');
        return;
      }

      try {
        const response = await fetch(`${API_DOMAIN}/api/v1/centroComercial`, {
          method: 'POST',
          headers: {
            'Content-Type': 'application/json',
            // si el backend requiere token tipo Bearer:
            Authorization: `Bearer ${sessionStorage.getItem('token') || ''}`
          },
          body: JSON.stringify({
            nombre_cc: this.centroComercial.nombre,
            nit_cc: this.centroComercial.nit,
            alias: this.centroComercial.alias,
            pagina_web: this.centroComercial.webSite,
            direccion_principal: this.centroComercial.direccionPrincipal,
            contacto_principal: this.centroComercial.contactoPrincipal,
            telefono_principal: this.centroComercial.telefonoPrincipal,
            correo_principal: this.centroComercial.correoElectronico,
            usuario_registro: usuarioRegistroId
          })
        });

        console.log('HTTP status centroComercial:', response.status);
        const data = await response.json().catch(() => null);
        console.log('Respuesta API centroComercial:', data);

        if (!response.ok || !data) {
          alert(data && data.mensaje ? data.mensaje : 'Error al guardar el Centro Comercial.');
          return;
        }

        if (data.resultado === true) {
          alert('Centro Comercial guardado.');
          this.cerrarCentroComercial();
        } else {
          alert(data.mensaje || 'Error al guardar el Centro Comercial.');
        }
      } catch (error) {
        console.error('Error al guardar Centro Comercial:', error);
        alert('Error al guardar el Centro Comercial.');
      }
    },
    
    cerrarCentroComercial() {
      this.currentContent = null;
      this.sidebarVisible = true;
    },

    abrirPorcentajesArriendo() {
      this.enPorcentajesArriendo = true;
    },

    guardarPorcentajesArriendo() {
      // Aquí podrías validar si quieres
      console.log('Porcentajes de arriendo:', this.porcentajesArriendo);
      alert('Porcentajes de arriendo guardados.');
      this.enPorcentajesArriendo = false; // volver al formulario de locatarios
    },

    cancelarPorcentajesArriendo() {
      this.enPorcentajesArriendo = false; // salir sin guardar
    },

    validarTodosIngresos() {
      this.ingresosDias.forEach(dia => {
        dia.validado = true;
      });
    },   
    
    formatFechaConDia(fechaISO) {
      if (!fechaISO) return '';
      const fecha = new Date(fechaISO);
      return fecha.toLocaleDateString('es-ES', {
        weekday: 'long',
        month: 'long',
        day: 'numeric'
      });    
    },   

    confirmarSalir() {
      if (!this.puedeAccederOpcion('salir')) {
        return;
      }

      if (confirm('¿Desea salir de la aplicación?')) {
        this.isAuthenticated = false;
        this.usuarioSesion = null;
        this.username = '';
        this.password = '';
        this.showLocatarios = false;
        this.currentContent = null;
        this.sidebarVisible = true; // ← ESTADO POR DEFECTO
        this.limpiarSesionAutenticacion();
      }
    }
  },
  watch: {
    'usuario.rol'(nuevoRol) {
      if (nuevoRol === 'administrador_centro_comercial') {
        this.locatarioSeleccionado = '';
      }
    }
  },
  mounted() {
    this.restaurarSesionAutenticacion();
  }
}
</script>

<style scoped>
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

.input-disabled {
  background-color: #f1f3f5;
  color: #6c757d;
}

body {
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  min-height: 100vh;
}

.ingreso-group {
  display: flex;
  align-items: center;
}

.currency-prefix {
  padding: 0 8px;
  background-color: #f1f3f5;
  border: 2px solid #e1e5e9;
  border-right: none;
  border-radius: 12px 0 0 12px;
  color: #495057;
  height: 44px;
  display: flex;
  align-items: center;
}

.ingreso-group input {
  border-radius: 0 12px 12px 0;
}

/* Pantalla de autenticación */
.auth-container {
  display: flex;
  align-items: center;
  justify-content: center;
  min-height: 100vh;
  padding: 20px;
}

.auth-card {
  background: white;
  padding: 40px;
  border-radius: 16px;
  box-shadow: 0 20px 40px rgba(0,0,0,0.1);
  width: 100%;
  max-width: 400px;
}

.auth-card h2 {
  text-align: center;
  margin-bottom: 30px;
  color: #333;
  font-size: 28px;
  font-weight: 600;
}

.input-group {
  margin-bottom: 20px;
}

.input-group input,
.input-group select {
  width: 100%;
  padding: 14px 16px;
  border: 2px solid #e1e5e9;
  border-radius: 12px;
  font-size: 16px;
  transition: all 0.3s ease;
}

.input-group input:focus,
.input-group select:focus {
  outline: none;
  border-color: #667eea;
  box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.1);
}

/* Base común para ambos botones */
.btn-primary,
.btn-secondary {
  padding: 12px 20px;
  border-radius: 10px;
  font-size: 16px;
  font-weight: 600;
  cursor: pointer;
  min-width: 140px;      /* mismo ancho mínimo */
  text-align: center;
  border: none;
}

/* Variantes de color */
.btn-primary {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
}

.btn-secondary {
  background: linear-gradient(135deg, #f87171 0%, #b91c1c 100%);
  color: #ffffff;
}

/* (Opcional) un pequeño efecto hover para ambos */
.btn-primary:hover,
.btn-secondary:hover {
  transform: translateY(-1px);
}

/* Selector de mes */
.month-picker {
  padding: 8px 12px;
  border-radius: 8px;
  border: 2px solid #e1e5e9;
  font-size: 14px;
}

/* Aplicación principal */
.main-app {
  height: 100vh;
  display: flex;
  flex-direction: column;
  background: #f8f9fa;
}

.header {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  padding: 20px 30px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  box-shadow: 0 2px 10px rgba(0,0,0,0.1);
}

.header h1 {
  font-size: 24px;
  font-weight: 700;
}

.user-info {
  font-size: 16px;
  opacity: 0.9;
}

.main-layout {
  display: flex;
  flex: 1;
  overflow: hidden;
}

/* Sidebar */
.sidebar {
  width: 280px;
  background: white;
  box-shadow: 2px 0 10px rgba(0,0,0,0.05);
  overflow-y: auto;
}

.menu-list {
  list-style: none;
  padding: 20px;
}

.menu-list > li {
  margin-bottom: 30px;
}

.menu-title {
  display: block;
  font-weight: 700;
  color: #495057;
  font-size: 14px;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  margin-bottom: 12px;
  padding-bottom: 8px;
  border-bottom: 2px solid #e9ecef;
}

.submenu {
  list-style: none;
}

.submenu li {
  padding: 12px 16px;
  cursor: pointer;
  border-radius: 8px;
  margin-bottom: 4px;
  font-weight: 500;
  color: #6c757d;
  display: flex;
  align-items: center;
  transition: all 0.2s ease;
}

.submenu li:hover {
  background: #f8f9ff;
  color: #667eea;
  transform: translateX(4px);
}

.menu-item-disabled {
  opacity: 0.45;
  cursor: not-allowed !important;
  pointer-events: auto;
}

.submenu li.menu-item-disabled:hover,
.menu-salir.menu-item-disabled:hover {
  background: transparent !important;
  color: #6c757d !important;
  transform: none;
}

.icon {
  margin-right: 12px;
  font-size: 18px;
}

.separator {
  height: 1px;
  background: #e9ecef;
  margin: 8px 0;
}

.menu-salir {
  margin-top: 40px;
  padding: 16px 20px !important;
  background: #fff5f5;
  border: 2px solid #fee2e2;
  color: #dc2626 !important;
  font-weight: 600;
}

.menu-salir:hover {
  background: #fef2f2 !important;
}

.menu-salir.menu-item-disabled {
  background: #f8f9fa;
  border-color: #e9ecef;
  color: #6c757d !important;
}

/* Contenido principal */
.main-content {
  flex: 1;
  padding: 30px;
  overflow-y: auto;
}

.content-placeholder {
  text-align: center;
  color: #6c757d;
  margin-top: 100px;
}

.form-container {
  background: white;
  border-radius: 16px;
  box-shadow: 0 10px 30px rgba(0,0,0,0.1);
  overflow: hidden;
}

.form-header {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  padding: 25px 30px;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.form-header h2 {
  font-size: 24px;
  font-weight: 600;
}

.locatario-form {
  padding: 40px;
}

.form-row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 24px;
  margin-bottom: 24px;
}

.input-group {
  display: flex;
  flex-direction: column;
}

.input-group label {
  font-weight: 600;
  color: #495057;
  margin-bottom: 8px;
  font-size: 14px;
}

.checkbox-group {
  flex-direction: row;
  align-items: center;
  gap: 12px;
}

.checkbox-label {
  display: flex;
  align-items: center;
  cursor: pointer;
  font-weight: 500;
}

.form-actions {
  display: flex;
  gap: 16px;
  justify-content: flex-end;
  margin-top: 40px;
}

.form-actions button {
  min-width: 120px;
}

/* Responsive Design */
@media (max-width: 768px) {
  .main-layout {
    flex-direction: column;
  }
  
  .sidebar {
    width: 100%;
    max-height: 60vh;
  }
  
  .form-row {
    grid-template-columns: 1fr;
  }
  
  .header {
    flex-direction: column;
    gap: 10px;
    text-align: center;
  }
  
  .header h1 {
    font-size: 20px;
  }
  
  .main-content {
    padding: 20px;
  }
  
  .locatario-form {
    padding: 20px;
  }
}

@media (max-width: 480px) {
  .auth-card {
    padding: 30px 20px;
    margin: 20px;
  }
  
  .form-header {
    flex-direction: column;
    gap: 15px;
    text-align: center;
  }
}
</style>