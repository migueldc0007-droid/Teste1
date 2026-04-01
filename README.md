-- ============================================
-- SISTEMA DE DOAÇÕES - REMOVER LIMITE
-- Interface gráfica moderna em Lua/LÖVE2D
-- ============================================

-- Variáveis globais
local window = {
    width = 800,
    height = 600,
    title = "Sistema de Doações - Remover Limite"
}

-- Cores (design moderno e harmonioso)
local colors = {
    background = {0.08, 0.08, 0.12, 1},        -- Fundo escuro elegante
    card = {0.15, 0.15, 0.22, 0.95},           -- Cards com leve transparência
    primary = {0.40, 0.60, 0.95, 1},           -- Azul moderno
    success = {0.30, 0.80, 0.50, 1},           -- Verde para sucesso
    warning = {0.95, 0.50, 0.30, 1},           -- Laranja para aviso
    danger = {0.95, 0.35, 0.45, 1},            -- Vermelho para ações importantes
    text = {0.95, 0.95, 0.98, 1},              -- Texto claro
    text_secondary = {0.70, 0.70, 0.80, 1},    -- Texto secundário
    border = {0.25, 0.25, 0.35, 1}             -- Bordas sutis
}

-- Dados do sistema
local system = {
    limit_enabled = true,           -- Limite ativo?
    current_donation = 850,         -- Doação atual (R$)
    max_limit = 1000,               -- Limite máximo (R$)
    removed_by = nil,               -- Quem removeu o limite
    removal_date = nil              -- Data da remoção
}

-- Estado do botão
local button = {
    x = 0,
    y = 0,
    width = 280,
    height = 60,
    hover = false,
    clicked = false,
    disabled = false,
    message = nil,
    message_timer = 0
}

-- Animações
local animations = {
    pulse = 0,
    pulse_direction = 1
}

-- Fontes
local fonts = {
    title = nil,
    subtitle = nil,
    body = nil,
    button = nil,
    small = nil
}

-- ============================================
-- FUNÇÕES AUXILIARES
-- ============================================

-- Carrega as fontes
local function loadFonts()
    -- Usando fontes padrão do sistema com diferentes tamanhos
    fonts.title = love.graphics.newFont(32, "bold")
    fonts.subtitle = love.graphics.newFont(20)
    fonts.body = love.graphics.newFont(16)
    fonts.button = love.graphics.newFont(18, "bold")
    fonts.small = love.graphics.newFont(12)
end

-- Formata valor monetário
local function formatMoney(value)
    return string.format("R$ %.2f", value)
end

-- Obtém a data atual formatada
local function getCurrentDate()
    return os.date("%d/%m/%Y %H:%M")
end

-- Desenha um card com sombra e bordas arredondadas
local function drawCard(x, y, width, height, color, radius)
    -- Sombra
    love.graphics.setColor(0, 0, 0, 0.2)
    love.graphics.rectangle("fill", x + 4, y + 4, width, height, radius)
    
    -- Card principal
    love.graphics.setColor(color)
    love.graphics.rectangle("fill", x, y, width, height, radius)
    
    -- Borda sutil
    love.graphics.setColor(colors.border)
    love.graphics.setLineWidth(1)
    love.graphics.rectangle("line", x, y, width, height, radius)
end

-- Desenha um botão com efeitos de hover
local function drawButton(x, y, width, height, text, isHover, isDisabled)
    local bgColor
    
    if isDisabled then
        bgColor = {0.35, 0.35, 0.45, 0.6}
    elseif isHover then
        -- Efeito de hover mais intenso
        bgColor = {colors.danger[1] + 0.1, colors.danger[2] + 0.05, colors.danger[3] + 0.05, 1}
    else
        bgColor = colors.danger
    end
    
    -- Sombra do botão
    love.graphics.setColor(0, 0, 0, 0.2)
    love.graphics.rectangle("fill", x + 2, y + 2, width, height, 12)
    
    -- Fundo do botão
    love.graphics.setColor(bgColor)
    love.graphics.rectangle("fill", x, y, width, height, 12)
    
    -- Borda
    love.graphics.setColor(colors.border)
    love.graphics.setLineWidth(1)
    love.graphics.rectangle("line", x, y, width, height, 12)
    
    -- Texto do botão
    love.graphics.setFont(fonts.button)
    love.graphics.setColor(colors.text)
    local text_width = fonts.button:getWidth(text)
    local text_height = fonts.button:getHeight()
    love.graphics.print(text, x + (width - text_width) / 2, y + (height - text_height) / 2)
end

-- Desenha a barra de progresso
local function drawProgressBar(x, y, width, height, current, maxValue)
    -- Fundo da barra
    love.graphics.setColor(0.2, 0.2, 0.3, 1)
    love.graphics.rectangle("fill", x, y, width, height, 8)
    
    -- Preenchimento
    local percentage = math.min(current / maxValue, 1)
    local fill_width = width * percentage
    
    -- Gradiente de cor baseado na porcentagem
    if percentage > 0.9 then
        love.graphics.setColor(colors.danger)
    elseif percentage > 0.7 then
        love.graphics.setColor(colors.warning)
    else
        love.graphics.setColor(colors.primary)
    end
    
    love.graphics.rectangle("fill", x, y, fill_width, height, 8)
    
    -- Borda
    love.graphics.setColor(colors.border)
    love.graphics.setLineWidth(1)
    love.graphics.rectangle("line", x, y, width, height, 8)
end

-- Remove o limite de doação
local function removeDonationLimit()
    if system.limit_enabled then
        system.limit_enabled = false
        system.removed_by = "Administrador"
        system.removal_date = getCurrentDate()
        
        -- Define mensagem de sucesso
        button.message = {
            text = "✅ LIMITE REMOVIDO COM SUCESSO!",
            type = "success",
            time = 3
        }
        button.message_timer = 3
        
        -- Feedback sonoro (opcional - descomente se quiser)
        -- love.audio.newSource("success.wav", "static"):play()
        
        return true
    end
    return false
end

-- Verifica se o mouse está sobre o botão
local function isMouseOverButton(mx, my)
    return mx >= button.x and mx <= button.x + button.width and
           my >= button.y and my <= button.y + button.height
end

-- ============================================
-- CALLBACKS DO LÖVE2D
-- ============================================

function love.load()
    -- Configuração da janela
    love.window.setMode(window.width, window.height, {
        resizable = false,
        vsync = true,
        title = window.title,
        minwidth = 600,
        minheight = 400
    })
    
    -- Carrega as fontes
    loadFonts()
    
    -- Posiciona o botão centralizado
    button.x = (window.width - button.width) / 2
    button.y = window.height - 120
    
    -- Define o fundo
    love.graphics.setBackgroundColor(colors.background)
end

function love.update(dt)
    -- Atualiza animação de pulso do botão
    if not button.disabled and system.limit_enabled then
        animations.pulse = animations.pulse + (dt * 3 * animations.pulse_direction)
        if animations.pulse > 1 then
            animations.pulse = 1
            animations.pulse_direction = -1
        elseif animations.pulse < 0.6 then
            animations.pulse = 0.6
            animations.pulse_direction = 1
        end
    end
    
    -- Atualiza timer da mensagem
    if button.message_timer > 0 then
        button.message_timer = button.message_timer - dt
        if button.message_timer <= 0 then
            button.message = nil
        end
    end
end

function love.draw()
    -- ========================================
    -- CABEÇALHO
    -- ========================================
    drawCard(40, 40, window.width - 80, 100, colors.card, 16)
    
    love.graphics.setFont(fonts.title)
    love.graphics.setColor(colors.text)
    love.graphics.print("💝 Sistema de Doações", 60, 60)
    
    love.graphics.setFont(fonts.subtitle)
    love.graphics.setColor(colors.text_secondary)
    love.graphics.print("Gerencie os limites de doação de forma profissional", 60, 100)
    
    -- ========================================
    -- CARD DE INFORMAÇÕES
    -- ========================================
    drawCard(40, 170, window.width - 80, 280, colors.card, 16)
    
    -- Status do limite
    love.graphics.setFont(fonts.body)
    love.graphics.setColor(colors.text_secondary)
    love.graphics.print("STATUS DO LIMITE:", 60, 190)
    
    love.graphics.setFont(fonts.title)
    if system.limit_enabled then
        love.graphics.setColor(colors.warning)
        love.graphics.print("⚠️ LIMITE ATIVO", 60, 220)
        
        love.graphics.setFont(fonts.body)
        love.graphics.setColor(colors.text_secondary)
        love.graphics.print("Valor máximo permitido por doação:", 60, 275)
        
        love.graphics.setFont(fonts.subtitle)
        love.graphics.setColor(colors.primary)
        love.graphics.print(formatMoney(system.max_limit), 60, 305)
    else
        love.graphics.setColor(colors.success)
        love.graphics.print("✅ LIMITE REMOVIDO", 60, 220)
        
        love.graphics.setFont(fonts.small)
        love.graphics.setColor(colors.text_secondary)
        love.graphics.print(string.format("Removido por: %s em %s", 
            system.removed_by or "N/A", 
            system.removal_date or "N/A"), 60, 270)
        
        love.graphics.setFont(fonts.body)
        love.graphics.setColor(colors.success)
        love.graphics.print("🎉 Doações sem restrições de valor!", 60, 310)
    end
    
    -- Linha divisória
    love.graphics.setColor(colors.border)
    love.graphics.setLineWidth(1)
    love.graphics.line(60, 360, window.width - 60, 360)
    
    -- Doação atual
    love.graphics.setFont(fonts.body)
    love.graphics.setColor(colors.text_secondary)
    love.graphics.print("DOAÇÃO ATUAL:", 60, 380)
    
    love.graphics.setFont(fonts.subtitle)
    love.graphics.setColor(colors.text)
    love.graphics.print(formatMoney(system.current_donation), 60, 410)
    
    -- Barra de progresso (só mostra se limite ativo)
    if system.limit_enabled then
        love.graphics.setFont(fonts.small)
        love.graphics.setColor(colors.text_secondary)
        love.graphics.print("Progresso em relação ao limite:", 60, 455)
        
        drawProgressBar(60, 485, window.width - 120, 12, system.current_donation, system.max_limit)
        
        love.graphics.setFont(fonts.small)
        love.graphics.setColor(colors.text_secondary)
        local percentage = (system.current_donation / system.max_limit) * 100
        love.graphics.print(string.format("%.1f%% do limite utilizado", percentage), 
            window.width - 150, 485)
    end
    
    -- ========================================
    -- BOTÃO PRINCIPAL
    -- ========================================
    
    -- Efeito de pulso se o limite estiver ativo
    if system.limit_enabled and animations.pulse < 1 then
        love.graphics.setColor(colors.danger[1], colors.danger[2], colors.danger[3], 0.3 * (1 - animations.pulse))
        love.graphics.circle("fill", button.x + button.width/2, button.y + button.height/2, 
            (button.width/2) * (0.8 + animations.pulse * 0.3))
    end
    
    -- Desenha o botão
    drawButton(button.x, button.y, button.width, button.height, 
        system.limit_enabled and "🚀 REMOVER LIMITE DE DOAÇÃO" or "✓ LIMITE JÁ REMOVIDO", 
        button.hover and system.limit_enabled, 
        not system.limit_enabled)
    
    -- ========================================
    -- MENSAGEM DE FEEDBACK
    -- ========================================
    if button.message then
        local msg_y = button.y - 50
        local msg_color = button.message.type == "success" and colors.success or colors.warning
        
        drawCard(button.x - 20, msg_y - 20, button.width + 40, 45, {0.1, 0.1, 0.15, 0.95}, 12)
        
        love.graphics.setFont(fonts.body)
        love.graphics.setColor(msg_color)
        local msg_width = fonts.body:getWidth(button.message.text)
        love.graphics.print(button.message.text, button.x + (button.width - msg_width) / 2, msg_y)
    end
    
    -- ========================================
    -- RODAPÉ
    ========================================
    love.graphics.setFont(fonts.small)
    love.graphics.setColor(colors.text_secondary)
    love.graphics.print("© 2025 Sistema de Doações - Gestão Profissional", 
        window.width / 2 - 180, window.height - 30)
end

function love.mousemoved(x, y)
    -- Atualiza estado de hover do botão
    button.hover = isMouseOverButton(x, y) and system.limit_enabled
end

function love.mousepressed(x, y, button_pressed)
    -- Verifica clique no botão
    if button_pressed == 1 and isMouseOverButton(x, y) and system.limit_enabled then
        removeDonationLimit()
        
        -- Feedback visual adicional: efeito de clique
        love.graphics.setColor(1, 1, 1, 0.5)
        love.graphics.circle("fill", x, y, 20)
    end
end

function love.resize(w, h)
    -- Atualiza dimensões da janela
    window.width = w
    window.height = h
    
    -- Reposiciona o botão
    button.x = (window.width - button.width) / 2
    button.y = window.height - 120
end

function love.keypressed(key)
    -- Tecla ESC fecha a aplicação
    if key == "escape" then
        love.event.quit()
    end
    
    -- Tecla R reinicia o sistema (para testes)
    if key == "r" and not system.limit_enabled then
        system.limit_enabled = true
        system.removed_by = nil
        system.removal_date = nil
        button.message = {
            text = "🔄 Sistema reiniciado. Limite reativado!",
            type = "success",
            time = 2
        }
        button.message_timer = 2
    end
end
