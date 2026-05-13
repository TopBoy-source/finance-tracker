# finance-tracker
An app that allows you to track your personal and business finances 
index.html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=yes, viewport-fit=cover">
  <title>Black & Gold Finance Tracker</title>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      background-color: #0a0a0a;
      font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
      color: #e6e6e6;
      padding: 16px;
      padding-bottom: 40px;
    }

    .app-container {
      max-width: 600px;
      margin: 0 auto;
    }

    .gold-text {
      color: #d4af37;
    }

    .btn-gold {
      background: linear-gradient(135deg, #d4af37 0%, #b8900f 100%);
      border: none;
      color: #0a0a0a;
      font-weight: 600;
      padding: 12px 24px;
      border-radius: 40px;
      cursor: pointer;
      transition: all 0.2s ease;
      font-size: 14px;
      font-weight: 600;
    }

    .btn-gold:active {
      transform: scale(0.97);
    }

    .btn-outline-gold {
      background: transparent;
      border: 1px solid #d4af37;
      color: #d4af37;
      padding: 8px 16px;
      border-radius: 40px;
      font-weight: 500;
      cursor: pointer;
    }

    .card {
      background-color: #111111;
      border-radius: 24px;
      padding: 20px;
      margin-bottom: 20px;
      border: 1px solid #2a2a2a;
    }

    .dashboard-grid {
      display: flex;
      flex-direction: column;
      gap: 16px;
      margin-bottom: 20px;
    }

    .tabs {
      display: flex;
      gap: 12px;
      margin-bottom: 20px;
    }

    .tab-btn {
      background: none;
      border: none;
      color: #aaa;
      font-size: 16px;
      font-weight: 600;
      padding: 10px 20px;
      border-radius: 40px;
      cursor: pointer;
      flex: 1;
    }

    .tab-btn.active {
      background: #1f1f1f;
      color: #d4af37;
      border: 1px solid #d4af3750;
    }

    .region-selector {
      display: flex;
      flex-direction: column;
      gap: 12px;
      margin-top: 12px;
    }

    select, input {
      background: #1e1e1e;
      border: 1px solid #3a3a3a;
      color: #e6e6e6;
      padding: 12px;
      border-radius: 20px;
      font-size: 14px;
      width: 100%;
    }

    .connection-badge {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      background: #1a1a1a;
      padding: 6px 12px;
      border-radius: 30px;
      font-size: 12px;
    }

    .status-connected {
      color: #4caf50;
    }

    .status-disconnected {
      color: #f44336;
    }

    .limit-input {
      background: #1e1e1e;
      border: 1px solid #333;
      color: #d4af37;
      padding: 8px 12px;
      border-radius: 20px;
      width: 100%;
    }

    table {
      width: 100%;
      border-collapse: collapse;
      font-size: 13px;
    }

    th, td {
      text-align: left;
      padding: 10px 4px;
      border-bottom: 1px solid #222;
    }

    .flex-row {
      display: flex;
      gap: 10px;
      flex-wrap: wrap;
      align-items: center;
    }

    .flex-between {
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    h1 { font-size: 24px; }
    h3 { font-size: 18px; margin-bottom: 12px; }
  </style>
</head>
<body>
<div class="app-container">
  <div class="flex-between" style="margin-bottom: 20px;">
    <h1>💰 <span class="gold-text">Black & Gold</span></h1>
    <div class="connection-badge"><span>🔐</span> Finance Tracker</div>
  </div>

  <!-- Region Settings -->
  <div class="card">
    <h3 class="gold-text">🌍 Region Settings</h3>
    <div class="region-selector">
      <select id="currencySelect">
        <option value="ZMW">🇿🇲 Zambian Kwacha (ZMW)</option>
        <option value="KES">🇰🇪 Kenyan Shilling (KES)</option>
        <option value="UGX">🇺🇬 Ugandan Shilling (UGX)</option>
        <option value="TZS">🇹🇿 Tanzanian Shilling (TZS)</option>
        <option value="NGN">🇳🇬 Nigerian Naira (NGN)</option>
        <option value="GHS">🇬🇭 Ghanaian Cedi (GHS)</option>
        <option value="ZAR">🇿🇦 South African Rand (ZAR)</option>
        <option value="USD">🇺🇸 US Dollar (USD)</option>
      </select>
      
      <select id="mobileMoneySelect">
        <option value="airtel,mtn,zamtel">📱 Airtel + MTN + Zamtel (Zambia)</option>
        <option value="mpesa,airtel">📱 M-Pesa + Airtel (Kenya/Tanzania)</option>
        <option value="mtn,moov">📱 MTN + Moov (West Africa)</option>
        <option value="orange,free">📱 Orange Money + Free (Francophone)</option>
        <option value="paypal,stripe">💳 PayPal + Stripe (Global)</option>
      </select>
      
      <select id="bankSelect">
        <option value="zanaco,absa,stanbic">🏦 Zanaco, Absa, Stanbic (Zambia)</option>
        <option value="kcb,equity,coop">🏦 KCB, Equity, Co-op (Kenya)</option>
        <option value="centenary,dfcu">🏦 Centenary, DFCU (Uganda)</option>
        <option value="crdb,nmb">🏦 CRDB, NMB (Tanzania)</option>
        <option value="gtb,firstbank,uba">🏦 GTB, FirstBank, UBA (Nigeria)</option>
        <option value="standard,fnb">🏦 Standard Bank, FNB (South Africa)</option>
      </select>
      
      <button class="btn-gold" id="applyRegionBtn">Apply Region</button>
    </div>
  </div>

  <!-- Business/Personal Tabs -->
  <div class="tabs">
    <button class="tab-btn active" data-view="personal">👤 Personal</button>
    <button class="tab-btn" data-view="business">🏢 Business</button>
  </div>

  <!-- Dashboard Content -->
  <div id="dashboardContent"></div>

  <!-- Manual Transaction -->
  <div class="card">
    <h3 class="gold-text">➕ Add Transaction</h3>
    <div style="display: flex; flex-direction: column; gap: 10px;">
      <input type="text" id="txDesc" placeholder="Description">
      <input type="number" id="txAmount" placeholder="Amount">
      <select id="txType">
        <option value="expense">💸 Expense</option>
        <option value="income">💰 Income</option>
      </select>
      <select id="txAccount"></select>
      <select id="txCategory">
        <option value="Food">Food</option>
        <option value="Transport">Transport</option>
        <option value="Bills">Bills</option>
        <option value="Salary">Salary</option>
        <option value="Business">Business</option>
      </select>
      <button class="btn-gold" id="addTransactionBtn">Add Entry</button>
    </div>
  </div>

  <!-- Limits Settings -->
  <div class="card">
    <h3 class="gold-text">⚙️ Limits & Enforcement</h3>
    <div style="display: flex; flex-direction: column; gap: 12px;">
      <div class="flex-row">
        <span>When exceeding limit:</span>
        <label><input type="radio" name="enforceMode" value="alert" checked> Alert</label>
        <label><input type="radio" name="enforceMode" value="block"> Block</label>
      </div>
      <button class="btn-outline-gold" id="saveLimitsBtn">Save Account Limits</button>
    </div>
    <div id="limitsPerAccountContainer" style="margin-top: 16px; display: flex; flex-direction: column; gap: 10px;"></div>
  </div>
</div>

<script>
  let transactions = [
    { id: "1", type: "expense", amount: 450, category: "Food", account: "zanaco", description: "Groceries", date: "2025-03-10", scope: "personal" },
    { id: "2", type: "expense", amount: 1200, category: "Bills", account: "airtel", description: "Electricity", date: "2025-03-12", scope: "personal" },
    { id: "3", type: "income", amount: 8000, category: "Salary", account: "zanaco", description: "Salary March", date: "2025-03-01", scope: "personal" }
  ];

  let currentView = "personal";
  let enforceMode = "alert";
  let currentCurrency = "ZMW";
  let currentMobileProviders = ["airtel", "mtn", "zamtel"];
  let currentBanks = ["zanaco", "absa", "stanbic"];
  let accountLimits = {};
  let connectionStatus = {};

  function getCurrencySymbol() {
    const symbols = { ZMW: "ZMW", KES: "KES", UGX: "UGX", TZS: "TZS", NGN: "₦", GHS: "₵", ZAR: "R", USD: "$" };
    return symbols[currentCurrency] || currentCurrency;
  }

  function updateRegion() {
    currentCurrency = document.getElementById("currencySelect").value;
    const mobileValue = document.getElementById("mobileMoneySelect").value;
    const bankValue = document.getElementById("bankSelect").value;
    
    if (mobileValue === "airtel,mtn,zamtel") currentMobileProviders = ["airtel", "mtn", "zamtel"];
    else if (mobileValue === "mpesa,airtel") currentMobileProviders = ["mpesa", "airtel"];
    else if (mobileValue === "mtn,moov") currentMobileProviders = ["mtn", "moov"];
    else if (mobileValue === "orange,free") currentMobileProviders = ["orange", "free"];
    else currentMobileProviders = ["paypal", "stripe"];
    
    if (bankValue === "zanaco,absa,stanbic") currentBanks = ["zanaco", "absa", "stanbic"];
    else if (bankValue === "kcb,equity,coop") currentBanks = ["kcb", "equity", "coop"];
    else if (bankValue === "centenary,dfcu") currentBanks = ["centenary", "dfcu"];
    else if (bankValue === "crdb,nmb") currentBanks = ["crdb", "nmb"];
    else if (bankValue === "gtb,firstbank,uba") currentBanks = ["gtb", "firstbank", "uba"];
    else currentBanks = ["standard", "fnb"];
    
    const allAccounts = [...currentMobileProviders, ...currentBanks, "cash"];
    allAccounts.forEach(acc => {
      if (!accountLimits[acc]) accountLimits[acc] = 5000;
      if (!connectionStatus[acc]) connectionStatus[acc] = { connected: Math.random() > 0.3, name: acc.toUpperCase() };
    });
    
    updateAccountSelect();
    render();
    showToast(`Region set to ${currentCurrency}`);
  }

  function updateAccountSelect() {
    const select = document.getElementById("txAccount");
    select.innerHTML = "";
    [...currentMobileProviders, ...currentBanks, "cash"].forEach(acc => {
      const option = document.createElement("option");
      option.value = acc;
      option.textContent = acc.toUpperCase() + (acc === "cash" ? " (Cash)" : (currentMobileProviders.includes(acc) ? " (Mobile)" : " (Bank)"));
      select.appendChild(option);
    });
  }

  function getMonthlyExpenseByAccount(scopeFilter) {
    const now = new Date();
    const currentYM = `${now.getFullYear()}-${String(now.getMonth()+1).padStart(2,'0')}`;
    const expensesMap = new Map();
    transactions.forEach(tx => {
      if (tx.type === "expense" && tx.scope === scopeFilter && tx.date.substring(0,7) === currentYM) {
        expensesMap.set(tx.account, (expensesMap.get(tx.account) || 0) + tx.amount);
      }
    });
    return expensesMap;
  }

  function attemptAddTransaction(txData) {
    if (txData.type !== "expense") {
      transactions.unshift({ ...txData, id: Date.now().toString() });
      render();
      return true;
    }
    
    const now = new Date();
    const currentYM = `${now.getFullYear()}-${String(now.getMonth()+1).padStart(2,'0')}`;
    let currentSpent = 0;
    transactions.forEach(t => {
      if (t.type === "expense" && t.account === txData.account && t.scope === txData.scope && t.date.substring(0,7) === currentYM) {
        currentSpent += t.amount;
      }
    });
    const limit = accountLimits[txData.account] || Infinity;
    if (currentSpent + txData.amount > limit) {
      if (enforceMode === "block") {
        showToast(`❌ Blocked: Exceeds ${txData.account} limit (${limit} ${getCurrencySymbol()})`);
        return false;
      } else {
        transactions.unshift({ ...txData, id: Date.now().toString() });
        render();
        showToast(`⚠️ Alert: Exceeded limit for ${txData.account}!`);
        return true;
      }
    }
    transactions.unshift({ ...txData, id: Date.now().toString() });
    return true;
  }

  function render() {
    const filteredTxns = transactions.filter(t => t.scope === currentView);
    let totalIncome = 0, totalExpense = 0;
    filteredTxns.forEach(t => {
      if (t.type === "income") totalIncome += t.amount;
      else totalExpense += t.amount;
    });
    const balance = totalIncome - totalExpense;
    const monthlyExpenses = getMonthlyExpenseByAccount(currentView);
    const symbol = getCurrencySymbol();
    const allAccounts = [...currentMobileProviders, ...currentBanks, "cash"];
    
    document.getElementById("dashboardContent").innerHTML = `
      <div class="dashboard-grid">
        <div class="card">
          <h3>📊 ${currentView === "personal" ? "Personal" : "Business"} Summary</h3>
          <p style="font-size: 32px; font-weight: bold;" class="gold-text">${symbol} ${balance.toFixed(2)}</p>
          <p>Income: ${symbol} ${totalIncome.toFixed(2)} | Expenses: ${symbol} ${totalExpense.toFixed(2)}</p>
        </div>
        <div class="card">
          <h3>🔗 Accounts & Limits</h3>
          ${allAccounts.map(acc => {
            const used = monthlyExpenses.get(acc) || 0;
            const limit = accountLimits[acc] || "∞";
            const status = connectionStatus[acc] || { connected: false };
            return `<div class="flex-between" style="margin-top: 8px;">
              <div><strong>${acc.toUpperCase()}</strong><br/><span class="${status.connected ? 'status-connected' : 'status-disconnected'}">● ${status.connected ? 'Connected' : 'Offline'}</span></div>
              <div style="text-align:right;">Used: ${symbol} ${used}<br/>Limit: ${limit === Infinity ? '∞' : symbol + ' ' + limit}</div>
            </div>`;
          }).join('')}
        </div>
      </div>
      <div class="card">
        <h3 class="gold-text">📋 Recent Transactions</h3>
        <table>
          <thead><tr><th>Date</th><th>Desc</th><th>Amount</th></tr></thead>
          <tbody>
            ${filteredTxns.slice(0,8).map(t => `<tr>
              <td>${t.date.slice(5)}</td>
              <td>${t.description}</td>
              <td style="color: ${t.type === 'income' ? '#d4af37' : '#f28b82'}">${t.type === 'income' ? '+' : '-'} ${symbol} ${t.amount}
            </td></tr>`).join('')}
          </tbody>
        </table>
      </div>
    `;
    
    const container = document.getElementById("limitsPerAccountContainer");
    if (container) {
      container.innerHTML = allAccounts.map(acc => `
        <div class="flex-between">
          <span>${acc.toUpperCase()}</span>
          <input type="number" id="limit_${acc}" class="limit-input" style="width:120px" value="${accountLimits[acc] === Infinity ? '' : accountLimits[acc]}" placeholder="No limit">
        </div>
      `).join('');
    }
  }

  function saveLimits() {
    const allAccounts = [...currentMobileProviders, ...currentBanks, "cash"];
    allAccounts.forEach(acc => {
      const input = document.getElementById(`limit_${acc}`);
      if (input) {
        const val = parseFloat(input.value);
        accountLimits[acc] = isNaN(val) ? Infinity : val;
      }
    });
    render();
    showToast("Limits saved");
  }

  function showToast(msg) {
    let toast = document.getElementById("toast");
    if (!toast) {
      toast = document.createElement("div");
      toast.id = "toast";
      toast.style.position = "fixed";
      toast.style.bottom = "20px";
      toast.style.left = "20px";
      toast.style.right = "20px";
      toast.style.background = "#1f1f1f";
      toast.style.borderLeft = "4px solid #d4af37";
      toast.style.padding = "12px";
      toast.style.borderRadius = "12px";
      toast.style.textAlign = "center";
      toast.style.zIndex = "9999";
      document.body.appendChild(toast);
    }
    toast.innerHTML = msg;
    toast.style.display = "block";
    setTimeout(() => toast.style.display = "none", 2500);
  }

  function handleAddTransaction() {
    const desc = document.getElementById("txDesc").value || "Manual";
    const amount = parseFloat(document.getElementById("txAmount").value);
    const type = document.getElementById("txType").value;
    const account = document.getElementById("txAccount").value;
    const category = document.getElementById("txCategory").value;
    if (!amount || amount <= 0) {
      showToast("Enter valid amount");
      return;
    }
    const success = attemptAddTransaction({
      type, amount, category, account, description: desc,
      date: new Date().toISOString().slice(0,10),
      scope: currentView, id: Date.now()
    });
    if (success) {
      document.getElementById("txAmount").value = "";
      document.getElementById("txDesc").value = "";
      render();
    }
  }

  // Event Listeners
  document.getElementById("applyRegionBtn").addEventListener("click", updateRegion);
  document.getElementById("addTransactionBtn").addEventListener("click", handleAddTransaction);
  document.getElementById("saveLimitsBtn").addEventListener("click", saveLimits);
  document.querySelectorAll('input[name="enforceMode"]').forEach(r => r.addEventListener("change", e => { if(e.target.checked) enforceMode = e.target.value; }));
  document.querySelectorAll(".tab-btn").forEach(btn => btn.addEventListener("click", () => {
    currentView = btn.dataset.view;
    document.querySelectorAll(".tab-btn").forEach(b => b.classList.remove("active"));
    btn.classList.add("active");
    render();
  }));
  
  updateRegion();
  render();
</script>
</body>
</html>