# 📘 Boas Práticas para Desenvolvimento iOS com SwiftUI  

Bem-vindo à seção de **boas práticas** para o desenvolvimento do nosso aplicativo iOS usando **SwiftUI**. Este guia ajudará a manter um código organizado, modular e eficiente.  

## 🌟 **1. Estrutura do Projeto**  
Mantenha uma organização clara do projeto seguindo **o padrão MVVM** e separando bem as responsabilidades.  

📂 **Exemplo de Estrutura:**  
```
/Projeto  
 ├── /App  
 │   ├── App.swift (Entry Point)  
 │   ├── AppRouter.swift (Gerencia a Navegação)  
 │  
 ├── /Views  
 │   ├── HomeView.swift  
 │   ├── ProfileView.swift  
 │  
 ├── /ViewModels  
 │   ├── HomeViewModel.swift  
 │   ├── ProfileViewModel.swift  
 │  
 ├── /Models  
 │   ├── User.swift  
 │   ├── Post.swift  
 │  
 ├── /Components (Componentes Reutilizáveis)  
 │   ├── CustomButton.swift  
 │   ├── AvatarView.swift  
 │  
 ├── /Services (Requisições e Banco de Dados)  
 │   ├── APIService.swift  
 │   ├── AuthService.swift  
```
➡ **Motivo:** Mantém o código modular, facilitando a escalabilidade.  

---

## 🧼 **2. Escrevendo Código Limpo**  
Para garantir um código fácil de entender e manter:  
✅ Use **nomes descritivos** para variáveis e métodos.  
✅ **Evite repetições** (DRY – *Don't Repeat Yourself*).  
✅ Use **estruturações claras** e evite funções muito longas.  

📌 **Exemplo ruim:**  
```swift
func btnTapped() {
    let u = fetchUserData()
    if let name = u?.name {
        print(name)
    }
}
```  
📌 **Exemplo melhor:**  
```swift
func handleProfileButtonTap() {
    guard let userName = fetchUserData()?.name else { return }
    print(userName)
}
```  
➡ **Motivo:** Nomes mais claros tornam o código mais legível e evitam ambiguidades.  

---

## 🚀 **3. Trabalhando com SwiftUI de Forma Eficiente**  
### 📌 **Evite a Recriação Desnecessária de Views**  
Sempre que possível, **use `@StateObject` para evitar a recriação de Views** dentro da árvore de visualização.  

📌 **Errado:**  
```swift
struct HomeView: View {
    var viewModel = HomeViewModel() // ⚠️ Cria um novo ViewModel toda vez
    var body: some View { ... }
}
```  
📌 **Correto:**  
```swift
struct HomeView: View {
    @StateObject var viewModel = HomeViewModel() // ✅ Preserva o estado  
    var body: some View { ... }
}
```  
➡ **Motivo:** Evita recriação desnecessária do `ViewModel` e melhora a performance.  

---

## 📡 **4. Gerenciando Dados e Requisições de API**  
Evite chamadas de rede desnecessárias e **mantenha os dados armazenados corretamente** para melhorar a experiência do usuário.  

📌 **Use um `ObservableObject` para gerenciar estados da API:**  
```swift
class HomeViewModel: ObservableObject {
    @Published var posts: [Post] = []
    
    func fetchPosts() {
        APIService.getPosts { [weak self] posts in
            DispatchQueue.main.async {
                self?.posts = posts
            }
        }
    }
}
```  
➡ **Motivo:** Mantém os dados da API de forma reativa e evita bloqueios na interface.  

---

## 🧪 **5. Escrevendo Testes Unitários**  
Testes garantem que o código **funcione corretamente antes de ser lançado**.  

📌 **Exemplo de teste unitário para um ViewModel:**  
```swift
import XCTest
@testable import MeuApp

class HomeViewModelTests: XCTestCase {
    func testFetchPosts() {
        let viewModel = HomeViewModel()
        viewModel.fetchPosts()
        
        XCTAssertFalse(viewModel.posts.isEmpty) // ✅ Testa se os posts foram carregados
    }
}
```
➡ **Motivo:** Garante que a funcionalidade está funcionando corretamente.  

---

## 🔥 **Conclusão**  
Seguir essas boas práticas ajudará o time a manter um código **organizado, performático e fácil de dar manutenção**. Se tiver dúvidas ou sugestões, sinta-se à vontade para contribuir! 🚀  