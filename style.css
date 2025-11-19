body {
    display: flex;
    justify-content: center;
    align-items: center;
    min-height: 100vh;
    background-color: #f0f2f5;
    font-family: Arial, sans-serif;
    margin: 0;
}

.calculator {
    border: 1px solid #ccc;
    border-radius: 10px;
    width: 300px;
    box-shadow: 0 0 20px rgba(0, 0, 0, 0.1);
    background-color: #fff;
    overflow: hidden; /* Untuk memastikan border-radius bekerja pada input */
}

.calculator-screen {
    width: 100%;
    height: 80px;
    background-color: #252525;
    color: #fff;
    text-align: right;
    padding: 10px 20px;
    font-size: 2.5em;
    border: none;
    box-sizing: border-box; /* Agar padding tidak menambah lebar */
}

.calculator-keys {
    padding: 15px;
}

.row {
    display: flex;
    justify-content: space-between;
    margin-bottom: 10px;
}

.row:last-child {
    margin-bottom: 0;
}

button {
    height: 60px;
    width: 60px;
    border: none;
    border-radius: 5px;
    font-size: 1.5em;
    cursor: pointer;
    background-color: #e0e0e0;
    transition: background-color 0.2s ease;
    flex: 1; /* Agar tombol merata dalam satu baris */
    margin: 0 5px; /* Spasi antar tombol */
}

button:hover {
    background-color: #d0d0d0;
}

.operator {
    background-color: #f79230;
    color: #fff;
}

.operator:hover {
    background-color: #e68120;
}

.all-clear {
    background-color: #dc3545;
    color: #fff;
}

.all-clear:hover {
    background-color: #c82333;
}

.equal-sign {
    background-color: #28a745;
    color: #fff;
    flex-grow: 2; /* Agar tombol sama dengan lebih lebar */
    margin-left: 5px;
}

.equal-sign:hover {
    background-color: #218838;
}

/* Sesuaikan lebar tombol untuk baris terakhir */
.row:last-child button:not(.equal-sign) {
    flex: none;
    width: 60px;
}

.row:last-child .equal-sign {
    width: calc(100% - (60px * 3 + 10px * 2 + 10px)); /* total lebar - (lebar 3 tombol + spasi antar tombol) */
    flex-grow: 1;
}

.decimal {
    width: 60px;
}