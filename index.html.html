<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Day Burger - Pedidos</title>
    <link rel="preload" as="image" href="hamburguer.png">
    <style>
        :root {
            --primary-color: #e50914;
            --secondary-color: #ff3b30;
            --dark-color: #121212;
            --card-bg: #1e1e1e;
            --text-color: #ffffff;
            --text-muted: #b3b3b3;
            --accent: #ff9800;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background-color: var(--dark-color);
            color: var(--text-color);
            padding-bottom: 50px;
        }

        header {
            background: linear-gradient(135deg, #1a0505 0%, #2b0808 100%);
            border-bottom: 3px solid var(--primary-color);
            padding: 20px 15px;
            text-align: center;
        }

        header h1 {
            color: var(--primary-color);
            font-size: 2.2rem;
            text-transform: uppercase;
            letter-spacing: 2px;
            margin-bottom: 5px;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.5);
        }

        header p {
            color: var(--text-muted);
            font-size: 0.95rem;
        }

        .container {
            max-width: 500px;
            margin: 20px auto;
            padding: 0 15px;
        }

        .card {
            background-color: var(--card-bg);
            border-radius: 12px;
            overflow: hidden;
            box-shadow: 0 8px 20px rgba(0,0,0,0.6);
            border: 1px solid #333;
            margin-bottom: 20px;
        }

        .product-image {
            width: 100%;
            height: auto;
            max-height: none;
            object-fit: contain;
            background: #000;
            display: block;
            border-bottom: 2px solid var(--primary-color);
        }

        .product-details {
            padding: 20px;
        }

        .product-title {
            font-size: 1.4rem;
            margin-bottom: 8px;
            color: #fff;
        }

        .product-desc {
            color: var(--text-muted);
            font-size: 0.9rem;
            margin-bottom: 15px;
            line-height: 1.4;
        }

        .product-price {
            font-size: 1.6rem;
            color: var(--accent);
            font-weight: bold;
            margin-bottom: 20px;
        }

        .quantity-control {
            display: flex;
            align-items: center;
            justify-content: space-between;
            background: #2a2a2a;
            padding: 10px 15px;
            border-radius: 8px;
            margin-bottom: 20px;
        }

        .quantity-control label {
            font-weight: bold;
            font-size: 1rem;
        }

        .qty-btns {
            display: flex;
            align-items: center;
            gap: 15px;
        }

        .qty-btns button {
            background: var(--primary-color);
            color: white;
            border: none;
            width: 35px;
            height: 35px;
            border-radius: 50%;
            font-size: 1.2rem;
            cursor: pointer;
            transition: 0.2s;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .qty-btns button:active {
            transform: scale(0.9);
        }

        #qty-value {
            font-size: 1.2rem;
            font-weight: bold;
            min-width: 20px;
            text-align: center;
        }

        .section-title {
            font-size: 1.1rem;
            margin-bottom: 10px;
            color: var(--primary-color);
            border-left: 4px solid var(--primary-color);
            padding-left: 8px;
        }

        .form-group {
            margin-bottom: 15px;
        }

        .form-group label {
            display: block;
            margin-bottom: 5px;
            font-size: 0.9rem;
            color: var(--text-muted);
        }

        .form-group input, .form-group textarea, .form-group select {
            width: 100%;
            padding: 12px;
            border-radius: 8px;
            border: 1px solid #444;
            background-color: #2a2a2a;
            color: white;
            font-size: 1rem;
        }

        .form-group input:focus, .form-group textarea:focus, .form-group select:focus {
            border-color: var(--primary-color);
            outline: none;
        }

        .payment-options {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 10px;
            margin-bottom: 15px;
        }

        .payment-option {
            background-color: #2a2a2a;
            border: 2px solid #444;
            border-radius: 8px;
            padding: 12px 5px;
            text-align: center;
            cursor: pointer;
            font-size: 0.9rem;
            font-weight: bold;
            transition: 0.2s;
        }

        .payment-option.selected {
            border-color: var(--primary-color);
            background-color: rgba(229, 9, 20, 0.15);
            color: var(--primary-color);
        }

        #pix-box {
            display: none;
            background: #252525;
            border: 1px dashed var(--accent);
            padding: 15px;
            border-radius: 8px;
            margin-bottom: 15px;
            text-align: center;
        }

        #pix-box p {
            font-size: 0.85rem;
            color: var(--text-muted);
            margin-bottom: 8px;
        }

        .pix-key-display {
            background: #121212;
            padding: 10px;
            border-radius: 6px;
            font-family: monospace;
            font-size: 0.95rem;
            color: var(--accent);
            margin-bottom: 10px;
            word-break: break-all;
        }

        .btn-copy {
            background: var(--accent);
            color: #000;
            border: none;
            padding: 8px 15px;
            border-radius: 5px;
            font-weight: bold;
            cursor: pointer;
            font-size: 0.85rem;
        }

        .summary-box {
            background: #252525;
            padding: 15px;
            border-radius: 8px;
            margin-bottom: 20px;
        }

        .summary-row {
            display: flex;
            justify-content: space-between;
            margin-bottom: 8px;
            font-size: 0.95rem;
        }

        .summary-row.total {
            font-size: 1.2rem;
            font-weight: bold;
            color: var(--accent);
            border-top: 1px solid #444;
            padding-top: 8px;
            margin-top: 8px;
        }

        .btn-whatsapp {
            width: 100%;
            background-color: #25d366;
            color: white;
            border: none;
            padding: 15px;
            border-radius: 8px;
            font-size: 1.1rem;
            font-weight: bold;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 10px;
            box-shadow: 0 4px 10px rgba(37, 211, 102, 0.3);
            transition: 0.2s;
        }

        .btn-whatsapp:hover {
            background-color: #20ba5a;
        }

        .pickup-badge {
            background: rgba(255, 152, 0, 0.15);
            color: var(--accent);
            border: 1px solid var(--accent);
            padding: 12px;
            border-radius: 8px;
            text-align: center;
            font-size: 0.9rem;
            font-weight: bold;
            margin-bottom: 20px;
            line-height: 1.4;
        }

        .stock-badge {
            background: #e50914;
            color: #fff;
            padding: 8px 15px;
            border-radius: 20px;
            font-size: 0.85rem;
            font-weight: bold;
            display: inline-block;
            margin-top: 8px;
        }

        .sold-out-box {
            display: none;
            background: rgba(229, 9, 20, 0.2);
            border: 2px solid var(--primary-color);
            padding: 20px;
            border-radius: 12px;
            text-align: center;
            margin-bottom: 20px;
        }

        .sold-out-box h2 {
            color: var(--primary-color);
            font-size: 1.5rem;
            margin-bottom: 10px;
        }
    </style>
</head>
<body>

    <header>
        <h1>Day Burger</h1>
        <p>Faça seu pedido e retire no balcão!</p>
        <p style="font-size: 0.85rem; color: #ff9800; margin-top: 5px; font-weight: bold;">📅 Retirada: Hoje (04 Dez) das 19:40h às 20:30h</p>
        <div id="stock-counter" class="stock-badge">🔥 Carregando estoque...</div>
    </header>

    <div class="container">
        
        <!-- Cartão de Vendas Esgotadas (Aparece quando atinge 50) -->
        <div id="sold-out-message" class="sold-out-box">
            <h2>⛔ PEDIDOS ESGOTADOS!</h2>
            <p>Atingimos o limite de <b>50 combos</b> para esta edição.</p>
            <p style="font-size: 0.9rem; color: var(--text-muted); margin-top: 8px;">Agradecemos a preferência! Fique atento para as próximas edições.</p>
        </div>

        <!-- Cartão do Produto Único -->
        <div class="card" id="product-card">
            <img src="hamburguer.png" loading="eager" fetchpriority="high" decoding="async" onerror="this.onerror=null; this.src=encodeURI('clássico burger + batata_be99ba.png');" alt="Combo Dia de Hambúrguer" class="product-image">
            <div class="product-details">
                <h2 class="product-title">Dia de Hambúrguer</h2>
                <p class="product-desc">Clássico Burger + Batata + Coca Zero 200ml (Feito na brasa)</p>
                <div class="product-price">R$ 30,00</div>

                <div class="quantity-control">
                    <label>Quantidade:</label>
                    <div class="qty-btns">
                        <button onclick="mudarQtd(-1)">-</button>
                        <span id="qty-value">1</span>
                        <button onclick="mudarQtd(1)">+</button>
                    </div>
                </div>
            </div>
        </div>

        <div class="pickup-badge" id="pickup-info">
            📍 Modalidade Exclusiva: RETIRADA NO LOCAL<br>
            <small style="font-weight: normal; color: #fff;">📅 Data de Retirada: <b>Hoje, dia 04 de dezembro</b> (das 19:40h às 20:30h)</small>
        </div>

        <!-- Formulário do Cliente -->
        <div class="card" id="form-card" style="padding: 20px;">
            <h3 class="section-title">Seus Dados</h3>
            
            <div class="form-group">
                <label>Seu Nome *</label>
                <input type="text" id="nome" placeholder="Digite seu nome completo">
            </div>

            <div class="form-group">
                <label>Telefone / WhatsApp *</label>
                <input type="tel" id="telefone" placeholder="(42) 99999-9999">
            </div>

            <div class="form-group">
                <label>Horário Estimado de Retirada para Hoje (04 Dez, entre 19:40h e 20:30h) *</label>
                <input type="time" id="horario" min="19:40" max="20:30" value="19:40">
            </div>

            <div class="form-group">
                <label>Observações do Pedido</label>
                <textarea id="obs" rows="2" placeholder="Ex: Sem cebola, pão bem selado..."></textarea>
            </div>

            <h3 class="section-title" style="margin-top: 20px;">Forma de Pagamento</h3>
            
            <div class="payment-options">
                <div class="payment-option selected" onclick="selecionarPagamento('Pix')">Pix</div>
                <div class="payment-option" onclick="selecionarPagamento('Cartão')">Cartão</div>
                <div class="payment-option" onclick="selecionarPagamento('Dinheiro')">Dinheiro</div>
            </div>

            <!-- Caixa Pix -->
            <div id="pix-box" style="display: block;">
                <p>Chave Pix (E-mail):</p>
                <div class="pix-key-display" id="pix-key-text">capg@alcancepontagrossa.com.br</div>
                <button class="btn-copy" onclick="copiarChavePix()">Copiar Chave Pix</button>
            </div>

            <!-- Resumo do Pedido -->
            <div class="summary-box">
                <div class="summary-row">
                    <span>Combos (<span id="summary-qtd">1</span>x):</span>
                    <span>R$ <span id="summary-subtotal">30,00</span></span>
                </div>
                <div class="summary-row total">
                    <span>Total a Pagar:</span>
                    <span>R$ <span id="summary-total">30,00</span></span>
                </div>
            </div>

            <!-- Botão Enviar WhatsApp -->
            <button id="btn-submit" class="btn-whatsapp" onclick="enviarPedido()">
                📲 Enviar Pedido via WhatsApp
            </button>
        </div>

    </div>

    <script>
        const LIMITE_PEDIDOS = 50;
        const PRECO_COMBO = 30.00;
        const SEU_NUMERO_WHATSAPP = "5542988150451";
        
        const API_URL = "https://api.countapi.xyz/v1/dayburger_pg_2026";
        
        let quantidade = 1;
        let formaPagamentoSelecionada = "Pix";
        let totalVendidosNuvem = 21; // Mantém a contagem de 21 já efetuados (Restam 29 de 50)

        async function buscarEstoqueNuvem() {
            try {
                const resp = await fetch(`${API_URL}/get/combos_vendidos`);
                if (resp.ok) {
                    const data = await resp.json();
                    if (data && data.value !== undefined) {
                        totalVendidosNuvem = Math.max(21, data.value);
                    }
                }
            } catch (err) {
                console.log("Usando contagem local fallback:", err);
                let localExtra = parseInt(localStorage.getItem('db_extra_pedidos') || '0');
                totalVendidosNuvem = 21 + localExtra;
            }
            atualizarInterfaceEstoque();
        }

        function atualizarInterfaceEstoque() {
            let restantes = LIMITE_PEDIDOS - totalVendidosNuvem;

            if (restantes <= 0) {
                document.getElementById('sold-out-message').style.display = 'block';
                document.getElementById('stock-counter').innerText = '⛔ LOTE ESGOTADO (50/50)';
                document.getElementById('form-card').style.display = 'none';
                document.getElementById('product-card').style.opacity = '0.5';
            } else {
                document.getElementById('stock-counter').innerText = `🔥 Restam ${restantes} de ${LIMITE_PEDIDOS} combos`;
            }
        }

        function mudarQtd(mudanca) {
            let restantes = LIMITE_PEDIDOS - totalVendidosNuvem;

            quantidade += mudanca;
            if (quantidade < 1) quantidade = 1;
            if (quantidade > restantes) {
                alert(`Ops! Só restam ${restantes} combo(s) disponível(is).`);
                quantidade = restantes;
            }
            
            document.getElementById('qty-value').innerText = quantidade;
            document.getElementById('summary-qtd').innerText = quantidade;
            
            let total = quantidade * PRECO_COMBO;
            document.getElementById('summary-subtotal').innerText = total.toFixed(2).replace('.', ',');
            document.getElementById('summary-total').innerText = total.toFixed(2).replace('.', ',');
        }

        function selecionarPagamento(metodo) {
            formaPagamentoSelecionada = metodo;
            
            const opcoes = document.querySelectorAll('.payment-option');
            opcoes.forEach(op => {
                if(op.innerText.includes(metodo)) {
                    op.classList.add('selected');
                } else {
                    op.classList.remove('selected');
                }
            });

            const pixBox = document.getElementById('pix-box');
            if(metodo === 'Pix') {
                pixBox.style.display = 'block';
            } else {
                pixBox.style.display = 'none';
            }
        }

        function copiarChavePix() {
            const chave = "capg@alcancepontagrossa.com.br";
            navigator.clipboard.writeText(chave).then(() => {
                alert("Chave Pix copiada com sucesso!");
            });
        }

        async function registrarVendaNuvem(qtd) {
            try {
                await fetch(`${API_URL}/hit/combos_vendidos?amount=${qtd}`);
            } catch (e) {
                let localExtra = parseInt(localStorage.getItem('db_extra_pedidos') || '0');
                localStorage.setItem('db_extra_pedidos', localExtra + qtd);
            }
        }

        async function enviarPedido() {
            let restantes = LIMITE_PEDIDOS - totalVendidosNuvem;
            if (restantes <= 0) {
                alert("Desculpe! Os pedidos se encerraram pois atingimos o limite de 50 combos.");
                atualizarInterfaceEstoque();
                return;
            }

            const nome = document.getElementById('nome').value.trim();
            const telefone = document.getElementById('telefone').value.trim();
            const horario = document.getElementById('horario').value;
            const obs = document.getElementById('obs').value.trim();

            if (!nome) {
                alert("Por favor, preencha o seu nome!");
                document.getElementById('nome').focus();
                return;
            }

            if (!telefone) {
                alert("Por favor, preencha o seu telefone/WhatsApp!");
                document.getElementById('telefone').focus();
                return;
            }

            if (!horario || horario < "19:40" || horario > "20:30") {
                alert("As retiradas ocorrem exclusivamente entre 19:40h e 20:30h!");
                document.getElementById('horario').focus();
                return;
            }

            await registrarVendaNuvem(quantidade);
            totalVendidosNuvem += quantidade;
            atualizarInterfaceEstoque();

            let total = (quantidade * PRECO_COMBO).toFixed(2).replace('.', ',');

            let mensagem = `🍔 *NOVO PEDIDO - DAY BURGER* 🍔\n`;
            mensagem += `*(Retirada no Local)*\n\n`;
            mensagem += `👤 *Cliente:* ${nome}\n`;
            mensagem += `📞 *Telefone:* ${telefone}\n`;
            mensagem += `📅 *Data de Retirada:* Hoje (04 Dez)\n`;
            mensagem += `⏰ *Horário de Retirada:* ${horario}h\n\n`;
            mensagem += `🛒 *Qtd de Combos:* ${quantidade}x Combo Clássico Burger + Batata + Coca Zero 200ml\n`;
            mensagem += `💰 *Valor Total:* R$ ${total}\n`;
            mensagem += `💳 *Forma de Pagamento:* ${formaPagamentoSelecionada}\n`;
            
            if (formaPagamentoSelecionada === 'Pix') {
                mensagem += `*(Cliente irá enviar o comprovante do Pix)*\n`;
            }

            if (obs) {
                mensagem += `📝 *Observações:* ${obs}\n`;
            }

            mensagem += `\nAguardando confirmação do pedido!`;

            const url = `https://api.whatsapp.com/send?phone=${SEU_NUMERO_WHATSAPP}&text=${encodeURIComponent(mensagem)}`;
            window.open(url, '_blank');
        }

        buscarEstoqueNuvem();
        setInterval(buscarEstoqueNuvem, 10000);
    </script>
</body>
</html>
