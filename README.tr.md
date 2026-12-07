# ChatGPT ile oturum açma

Web uygulamanıza Türkçe bir oturum açma düğmesi ekleyebilirsiniz. SDK düğmeyi ve etkileşim durumunu yönetir. OAuth geri çağrısını işlemek, kimlik bilgilerini doğrulamak ve kullanıcının oturumunu oluşturmak uygulamanızın sorumluluğundadır.

![Açık ve koyu temalarda ChatGPT ile oturum açma düğmeleri](docs/images/button-gallery.png)

## React ile Türkçe düğme ekleme

React 18 veya 19 kullanan projede iki paketi yükleyin.

```sh
npm install @openai/auth @openai/auth-react
```

```tsx
import { ChatGPTAuthProvider, ChatGPTSignInButton } from '@openai/auth-react';

export function SignIn() {
  return (
    <ChatGPTAuthProvider options={{ authPath: '/auth/chatgpt' }}>
      <ChatGPTSignInButton locale="tr" width="full" />
    </ChatGPTAuthProvider>
  );
}
```

`locale="tr"` ile düğmede **ChatGPT ile oturum aç** görünür. Devam etme seçeneğinin metni **ChatGPT ile devam et** şeklindedir. İki metin de [paketin Türkçe kataloğunda](localization/locales/tr.json) bulunur.

`/auth/chatgpt`, uygulamanızda GET isteği aldığında giriş akışını başlatan bir yol olmalıdır. Kimlik doğrulama kütüphaneniz girişi bir JavaScript işleviyle başlatıyorsa bir [bağdaştırıcı](docs/getting-started.md#connect-an-auth-client) kullanabilirsiniz. [Next.js ve Auth.js örneği](examples/authjs/README.md) bu yöntemi gösterir.

## JavaScript ile Türkçe düğme ekleme

```sh
npm install @openai/auth
```

Sayfada düğmenin görüneceği öğeyi oluşturun.

```html
<div id="sign-in"></div>
```

Öğe oluşturulduktan sonra düğmeyi bağlayın.

```js
import { createChatGPTAuth } from '@openai/auth/client';

const auth = createChatGPTAuth({ authPath: '/auth/chatgpt' });
const button = auth.mountSignInButton(document.getElementById('sign-in'), {
  locale: 'tr',
  width: 'full',
});
```

Düğmeyi kaldırırken `await button.destroy()`, istemciyi kapatırken `await auth.destroy()` çağırın. React ve JavaScript sürümleri için aynı OAuth istemcisi ve sunucu tarafı oturum akışı gerekir. Oturumun açıldığını uygulamanızın doğrulanmış oturum bilgisinden kontrol edin. SDK'nın `complete` olayı düğmeyle başlatılan etkileşimin tamamlandığını bildirir.

## Uygulamanıza uygun kılavuz

| İhtiyaç                                   | Belge                                            |
| ----------------------------------------- | ------------------------------------------------ |
| İlk kurulum ve OAuth bağlantısı           | [Başlangıç](docs/getting-started.md)             |
| React bileşenleri ve profil fotoğrafı     | [React paketi](packages/react/README.md)         |
| DOM düğmeleri, hata yönetimi ve temizleme | [JavaScript paketi](packages/core/README.md)     |
| Giriş akışını taklit eden yerel örnek     | [Tarayıcı örnekleri](examples/browser/README.md) |
| Dil seçimi ve yazı yönü                   | [Yerelleştirme](docs/localization.md)            |
| Klavye kullanımı, odak ve hatalar         | [Erişilebilirlik](docs/accessibility.md)         |
| Harici stil dosyası kullanımı             | [İçerik güvenlik politikası](docs/csp.md)        |

[Tüm belgeler](docs/README.md) · [Katkı kılavuzu](docs/contributing.md) · [Apache 2.0 lisansı](LICENSE) · [Üçüncü taraf bildirimleri](NOTICE) · [İngilizce belge](README.md)
