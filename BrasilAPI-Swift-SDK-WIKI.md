# BrasilAPI Swift SDK WIKI

[![Swift Package Manager](https://img.shields.io/badge/SPM-Compatible-brightgreen.svg)](https://swift.org/package-manager/)

Uma SDK Swift para acessar os serviços da [BrasilAPI](https://brasilapi.com.br) de forma simples e integrada.

## 📦 Instalação

A SDK está disponível via [Swift Package Manager (SPM)](https://swift.org/package-manager/). Para adicioná-la ao seu projeto:

1. No Xcode, vá para `File > Add Packages`
2. Insira a URL do repositório: `https://github.com/seu-usuario/BrasilAPI-Swift`
3. Escolha a versão desejada e adicione o pacote ao seu projeto

Ou, se preferir, adicione manualmente ao `Package.swift`:

```swift
dependencies: [
    .package(url: "https://github.com/seu-usuario/BrasilAPI-Swift", from: "1.0.0")
]
```

## 🔧 Funcionalidades Implementadas

### 🏦 Bancos
### Listar Bancos

Retorna informações de todos os bancos do Brasil:

```swift
import SwiftUI
import BrasilAPI

struct ContentView: View {
    @State var banks: [BrasilAPIBankModel] = []
    var body: some View {
        VStack {
            List(banks, id: \.self) { bank in
                Text(bank.name ?? "")
            }
        }
        .task {
            do {
                banks = try await BrasilAPI().banking.listBanks()
            } catch {
                print(error)
            }
        }
    }
}
```
O método retorna uma lista de objetos do tipo `[BrasilAPIBankModel]`:
```swift
public struct BrasilAPIBankModel: Codable {
    let ispb: String
    let name: String?
    let code: Int?
    let fullName: String?
}
```

### Buscar banco pelo código
Busca as informações de um banco a partir de um código:
```swift
[...]
var bank: BrasilAPIBankModel = try await BrasilAPI().banking.getBankByCode(code: String)
```
O método retorna a mesma modelagem de cima, mas como um único item do tipo `BrasilAPIBankModel`

---
### 💱 Câmbio
### Buscar Moedas [🛠️ WIP]
### Buscar Cotação [🛠️ WIP]
---
### 📍 CEP
---
### 📍 CEP v2
---
### 🏢 CNPJ
---
### 🏦 Corretoras
---
### 🌡️ CPTEC
---
### 📱 DDD
---
### 🎉 Feriados Nacionais
---
### 🚗 FIPE
---
### 🔎 IBGE
---
### 🔢 ISBN
---
### 🏢 NCM
---
### 💰 PIX
---
### 🌎 Registro BR
---
### 💸 Taxas
---

## 📄 Licença

---

Este projeto é licenciado sob a [MIT License](LICENSE).

## 🤝 Contribuindo

Contribuições são bem-vindas! Sinta-se à vontade para abrir issues e pull requests.

---
Created with ❤️ by [Lucas Hubert](https://github.com/LucasJorgeHubert).