CHRONOS LE LOCLE — projeto para Galaxy Watch 7

O que está incluído:
- Mostrador analógico circular em Watch Face Format (WFF) v2.
- Ponteiros de hora e minuto que acompanham o horário do relógio.
- Segundeiro com varredura contínua (Sweep) e oculto no modo ambiente.
- Arte do mostrador e ponteiros em recursos separados.

IMPORTANTE: este pacote é o PROJETO-FONTE, não um APK já compilado.
O ambiente em que o projeto foi preparado não possui Android SDK/Gradle, então não foi possível gerar nem validar um APK aqui.

COMO GERAR O APK NO WINDOWS:
1. Instale/abra Android Studio (versão recente) e instale Android SDK Platform 35.
2. Extraia a pasta Chronos_LeLocle_WatchFace.
3. No Android Studio, escolha File > Open e selecione essa pasta.
4. Aguarde o Gradle Sync. Se pedir, aceite instalar Android Gradle Plugin/SDK.
5. Use Build > Build Bundle(s) / APK(s) > Build APK(s).
6. O APK de debug será gerado em app\build\outputs\apk\debug\app-debug.apk.

INSTALAR NO RELÓGIO:
- Ative Opções do desenvolvedor e Depuração sem fio no Galaxy Watch 7.
- Emparelhe o relógio com o ADB do computador (mesma rede Wi-Fi).
- Instale o APK pelo Android Studio ou `adb install app-debug.apk`.
- No relógio, mantenha pressionado o mostrador > Adicionar > Chronos Le Locle.

COMPATIBILIDADE:
Galaxy Watch 7 (Wear OS 5 / API 34) ou superior. WFF v2.
O mostrador de fundo mantém o número de data “8” da referência visual; a janela ainda não é uma complicação dinâmica.

A marca Tissot/Le Locle é reproduzida apenas como referência estética solicitada pelo usuário; este projeto não é oficial nem afiliado à Tissot.
