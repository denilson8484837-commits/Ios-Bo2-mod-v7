name: iOS IPA
# Arquivo único: cria o projeto iOS inteiro, compila sem assinatura e gera o IPA.
on:
  workflow_dispatch:
permissions:
  contents: read
jobs:
  ipa:
    runs-on: macos-14
    steps:
      - name: Criar arquivos do projeto
        run: |
          mkdir -p ios ios/App ios/Native
          cat > ios/project.yml <<'BO2EOF'
          name: BO2iOS
          options:
            bundleIdPrefix: org.bo2port
            deploymentTarget:
              iOS: "16.0"
          settings:
            base:
              SWIFT_VERSION: "5.0"
              CLANG_CXX_LANGUAGE_STANDARD: "c++20"
          targets:
            BO2iOS:
              type: application
              platform: iOS
              sources:
                - path: App
                - path: Native
              info:
                path: App/Info.plist
                properties:
                  CFBundleDisplayName: BO2
                  UILaunchScreen: {}
                  UIRequiresFullScreen: true
                  UIFileSharingEnabled: true
                  LSSupportsOpeningDocumentsInPlace: true
                  UIStatusBarHidden: true
                  UISupportedInterfaceOrientations:
                    - UIInterfaceOrientationLandscapeLeft
                    - UIInterfaceOrientationLandscapeRight
              settings:
                base:
                  PRODUCT_BUNDLE_IDENTIFIER: org.bo2port.ios
                  PRODUCT_NAME: BO2iOS
                  SWIFT_OBJC_BRIDGING_HEADER: Native/BO2-Bridging-Header.h
                  GCC_PREPROCESSOR_DEFINITIONS: ["$(inherited)", "BO2_IOS_HAS_RUNTIME=0"]
          BO2EOF
          cat > ios/App/AppDelegate.swift <<'BO2EOF'
          import UIKit

          @main
          final class AppDelegate: UIResponder, UIApplicationDelegate {
              var window: UIWindow?

              func application(_ application: UIApplication,
                               didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
                  let window = UIWindow(frame: UIScreen.main.bounds)
                  window.rootViewController = LauncherViewController()
                  window.makeKeyAndVisible()
                  self.window = window
                  return true
              }

              func application(_ application: UIApplication,
                               supportedInterfaceOrientationsFor window: UIWindow?) -> UIInterfaceOrientationMask {
                  .landscape
              }
          }
          BO2EOF
          cat > ios/App/GameFolder.swift <<'BO2EOF'
          import Foundation

          /// Guarda e valida a pasta do jogo escolhida pelo usuário (equivale ao GameLaunch.java do Android).
          enum GameFolder {
              private static let key = "game_folder_bookmark"

              static func remember(_ url: URL) throws {
                  let scoped = url.startAccessingSecurityScopedResource()
                  defer { if scoped { url.stopAccessingSecurityScopedResource() } }
                  let data = try url.bookmarkData(options: [], includingResourceValuesForKeys: nil, relativeTo: nil)
                  UserDefaults.standard.set(data, forKey: key)
              }

              static func saved() -> URL? {
                  guard let data = UserDefaults.standard.data(forKey: key) else { return nil }
                  var stale = false
                  guard let url = try? URL(resolvingBookmarkData: data, options: [], relativeTo: nil,
                                           bookmarkDataIsStale: &stale) else {
                      forget()
                      return nil
                  }
                  if stale { try? remember(url) }
                  return url
              }

              static func forget() { UserDefaults.standard.removeObject(forKey: key) }

              /// A pasta precisa ter o jogo (00007000 ou um .iso) e o Title Update 18 (000B0000).
              /// Chame com o acesso security-scoped já aberto.
              static func looksLikeGameFolder(_ url: URL) -> Bool {
                  let items = (try? FileManager.default.contentsOfDirectory(
                      at: url, includingPropertiesForKeys: [.isDirectoryKey])) ?? []
                  var game = false, update = false
                  for item in items {
                      let name = item.lastPathComponent
                      let isDir = (try? item.resourceValues(forKeys: [.isDirectoryKey]).isDirectory) ?? false
                      if isDir && name == "00007000" { game = true }
                      if !isDir && name.lowercased().hasSuffix(".iso") { game = true }
                      if isDir && name == "000B0000" { update = true }
                  }
                  return game && update
              }
          }
          BO2EOF
          cat > ios/App/LauncherViewController.swift <<'BO2EOF'
          import UIKit
          import UniformTypeIdentifiers

          final class LauncherViewController: UIViewController, UIDocumentPickerDelegate {
              private let status = UILabel()
              private let pick = UIButton(type: .system)
              private let play = UIButton(type: .system)

              override func viewDidLoad() {
                  super.viewDidLoad()
                  view.backgroundColor = .black

                  let title = UILabel()
                  title.text = "Black Ops II (iOS, experimental)"
                  title.textColor = .white
                  title.font = .boldSystemFont(ofSize: 26)

                  status.textColor = .lightGray
                  status.numberOfLines = 0
                  status.textAlignment = .center

                  pick.setTitle("Escolher pasta do jogo", for: .normal)
                  pick.addTarget(self, action: #selector(choose), for: .touchUpInside)
                  play.setTitle("Jogar", for: .normal)
                  play.addTarget(self, action: #selector(start), for: .touchUpInside)

                  let stack = UIStackView(arrangedSubviews: [title, status, pick, play])
                  stack.axis = .vertical
                  stack.alignment = .center
                  stack.spacing = 18
                  stack.translatesAutoresizingMaskIntoConstraints = false
                  view.addSubview(stack)
                  NSLayoutConstraint.activate([
                      stack.centerXAnchor.constraint(equalTo: view.centerXAnchor),
                      stack.centerYAnchor.constraint(equalTo: view.centerYAnchor),
                      stack.widthAnchor.constraint(lessThanOrEqualTo: view.widthAnchor, multiplier: 0.8),
                  ])
                  refresh()
              }

              override var supportedInterfaceOrientations: UIInterfaceOrientationMask { .landscape }
              override var prefersStatusBarHidden: Bool { true }

              private func refresh() {
                  var lines: [String] = []
                  if let url = GameFolder.saved() {
                      lines.append("Pasta do jogo: \(url.lastPathComponent)")
                  } else {
                      lines.append("Escolha a pasta que contém 00007000 (ou o .iso) e 000B0000 (Title Update 18).")
                  }
                  if !Bo2Bridge.runtimeAvailable() {
                      lines.append("Motor do jogo ainda não incluído neste build (veja ios/README.md).")
                  }
                  status.text = lines.joined(separator: "\n\n")
                  play.isEnabled = GameFolder.saved() != nil && Bo2Bridge.runtimeAvailable()
              }

              @objc private func choose() {
                  let picker = UIDocumentPickerViewController(forOpeningContentTypes: [.folder])
                  picker.delegate = self
                  present(picker, animated: true)
              }

              func documentPicker(_ controller: UIDocumentPickerViewController, didPickDocumentsAt urls: [URL]) {
                  guard let url = urls.first else { return }
                  let scoped = url.startAccessingSecurityScopedResource()
                  defer { if scoped { url.stopAccessingSecurityScopedResource() } }
                  guard GameFolder.looksLikeGameFolder(url) else {
                      alert("Pasta inválida", "Não encontrei 00007000 (ou .iso) e 000B0000 nessa pasta.")
                      return
                  }
                  do { try GameFolder.remember(url) } catch { alert("Erro", error.localizedDescription) }
                  refresh()
              }

              @objc private func start() {
                  guard let url = GameFolder.saved() else { return }
                  let game = GameViewController(gameFolder: url)
                  game.modalPresentationStyle = .fullScreen
                  present(game, animated: true)
              }

              private func alert(_ title: String, _ message: String) {
                  let a = UIAlertController(title: title, message: message, preferredStyle: .alert)
                  a.addAction(UIAlertAction(title: "OK", style: .default))
                  present(a, animated: true)
              }
          }
          BO2EOF
          cat > ios/App/GameViewController.swift <<'BO2EOF'
          import UIKit
          import QuartzCore

          final class MetalView: UIView {
              override class var layerClass: AnyClass { CAMetalLayer.self }
              var metalLayer: CAMetalLayer { layer as! CAMetalLayer }
          }

          final class GameViewController: UIViewController {
              private let gameFolder: URL
              private let metalView = MetalView()
              private let controls = TouchControlsView()
              private var scoped = false

              init(gameFolder: URL) {
                  self.gameFolder = gameFolder
                  super.init(nibName: nil, bundle: nil)
              }
              required init?(coder: NSCoder) { fatalError("init(coder:) não é usado") }

              override var prefersStatusBarHidden: Bool { true }
              override var prefersHomeIndicatorAutoHidden: Bool { true }
              override var supportedInterfaceOrientations: UIInterfaceOrientationMask { .landscape }

              override func viewDidLoad() {
                  super.viewDidLoad()
                  view.backgroundColor = .black
                  metalView.frame = view.bounds
                  metalView.autoresizingMask = [.flexibleWidth, .flexibleHeight]
                  view.addSubview(metalView)
                  controls.frame = view.bounds
                  controls.autoresizingMask = [.flexibleWidth, .flexibleHeight]
                  view.addSubview(controls)
                  controls.onState = { b, lt, rt, lx, ly in
                      Bo2Bridge.setTouchButtons(Int32(b), lt: Int32(lt), rt: Int32(rt),
                                                lx: Int32(lx), ly: Int32(ly), rx: 0, ry: 0)
                  }
                  controls.onLook = { action, pointer, x, y, w, h in
                      Bo2Bridge.touchLookAction(Int32(action), pointer: Int32(pointer),
                                                x: Float(x), y: Float(y), width: Float(w), height: Float(h))
                  }
                  UIApplication.shared.isIdleTimerDisabled = true
              }

              override func viewDidAppear(_ animated: Bool) {
                  super.viewDidAppear(animated)
                  scoped = gameFolder.startAccessingSecurityScopedResource()
                  let files = FileManager.default.urls(for: .documentDirectory, in: .userDomainMask)[0]
                  guard Bo2Bridge.configure(withGamePath: gameFolder.path, filesPath: files.path) else {
                      dismiss(animated: true)
                      return
                  }
                  let scale = view.window?.screen.scale ?? UIScreen.main.scale
                  metalView.metalLayer.contentsScale = scale
                  metalView.metalLayer.drawableSize = CGSize(width: metalView.bounds.width * scale,
                                                             height: metalView.bounds.height * scale)
                  Bo2Bridge.start(with: metalView.metalLayer)
              }

              override func viewDidDisappear(_ animated: Bool) {
                  super.viewDidDisappear(animated)
                  Bo2Bridge.stop()
                  if scoped { gameFolder.stopAccessingSecurityScopedResource(); scoped = false }
                  UIApplication.shared.isIdleTimerDisabled = false
              }
          }
          BO2EOF
          cat > ios/App/TouchControlsView.swift <<'BO2EOF'
          import UIKit

          /// Controles de toque. Gera o mesmo formato de estado que o Android envia ao motor:
          /// botões XInput, gatilhos 0-255 e analógico esquerdo -32768...32767.
          /// A câmera (lado direito) usa os mesmos códigos de ação do Android: 0 = toque, 1 = mover, 2 = soltar, 3 = cancelar.
          final class TouchControlsView: UIView {
              private enum Trigger { case none, lt, rt }
              private struct Button {
                  let label: String
                  let mask: Int
                  let trigger: Trigger
                  let fx: CGFloat, fy: CGFloat   // posição relativa à tela
                  let radius: CGFloat
              }
              private enum Role { case button(Int), stick(CGPoint), look(Int) }

              // Máscaras XInput (o Android também limpa 0x0C00).
              private let buttons: [Button] = [
                  Button(label: "A",  mask: 0x1000, trigger: .none, fx: 0.93, fy: 0.74, radius: 34),
                  Button(label: "B",  mask: 0x2000, trigger: .none, fx: 0.86, fy: 0.55, radius: 30),
                  Button(label: "X",  mask: 0x4000, trigger: .none, fx: 0.79, fy: 0.74, radius: 30),
                  Button(label: "Y",  mask: 0x8000, trigger: .none, fx: 0.93, fy: 0.45, radius: 28),
                  Button(label: "RB", mask: 0x0200, trigger: .none, fx: 0.80, fy: 0.30, radius: 28),
                  Button(label: "LB", mask: 0x0100, trigger: .none, fx: 0.20, fy: 0.30, radius: 28),
                  Button(label: "RT", mask: 0,      trigger: .rt,   fx: 0.88, fy: 0.15, radius: 34),
                  Button(label: "LT", mask: 0,      trigger: .lt,   fx: 0.12, fy: 0.15, radius: 34),
                  Button(label: "ST", mask: 0x0010, trigger: .none, fx: 0.56, fy: 0.08, radius: 20),
                  Button(label: "BK", mask: 0x0020, trigger: .none, fx: 0.44, fy: 0.08, radius: 20),
              ]

              var onState: ((_ buttons: Int, _ lt: Int, _ rt: Int, _ lx: Int, _ ly: Int) -> Void)?
              var onLook: ((_ action: Int, _ pointer: Int, _ x: CGFloat, _ y: CGFloat, _ w: CGFloat, _ h: CGFloat) -> Void)?

              private var roles: [UITouch: Role] = [:]
              private var pressed = Set<Int>()
              private var stickCenter: CGPoint?
              private var stickThumb: CGPoint?
              private var nextPointer = 1
              private let stickRadius: CGFloat = 70

              override init(frame: CGRect) {
                  super.init(frame: frame)
                  isMultipleTouchEnabled = true
                  backgroundColor = .clear
              }
              required init?(coder: NSCoder) { fatalError("init(coder:) não é usado") }

              private func center(_ b: Button) -> CGPoint { CGPoint(x: bounds.width * b.fx, y: bounds.height * b.fy) }

              private func hitButton(_ p: CGPoint) -> Int? {
                  for (i, b) in buttons.enumerated() {
                      let c = center(b)
                      if hypot(p.x - c.x, p.y - c.y) <= b.radius + 8 { return i }
                  }
                  return nil
              }

              private func publish() {
                  var mask = 0, lt = 0, rt = 0
                  for i in pressed {
                      let b = buttons[i]
                      switch b.trigger {
                      case .lt: lt = 255
                      case .rt: rt = 255
                      case .none: mask |= b.mask
                      }
                  }
                  var lx = 0, ly = 0
                  if let c = stickCenter, let t = stickThumb {
                      let dx = max(-1, min(1, (t.x - c.x) / stickRadius))
                      let dy = max(-1, min(1, (t.y - c.y) / stickRadius))
                      lx = Int(dx * 32767)
                      ly = Int(-dy * 32767)           // na tela y cresce para baixo; no gamepad, para cima
                  }
                  onState?(mask & 0xF3FF, lt, rt, lx, ly)
                  setNeedsDisplay()
              }

              override func touchesBegan(_ touches: Set<UITouch>, with event: UIEvent?) {
                  for t in touches {
                      let p = t.location(in: self)
                      if let i = hitButton(p) {
                          roles[t] = .button(i); pressed.insert(i)
                      } else if p.x < bounds.width * 0.45, stickCenter == nil {
                          roles[t] = .stick(p); stickCenter = p; stickThumb = p
                      } else if p.x >= bounds.width * 0.45 {
                          let id = nextPointer; nextPointer += 1
                          roles[t] = .look(id)
                          onLook?(0, id, p.x / bounds.width, p.y / bounds.height, bounds.width, bounds.height)
                      }
                  }
                  publish()
              }

              override func touchesMoved(_ touches: Set<UITouch>, with event: UIEvent?) {
                  for t in touches {
                      let p = t.location(in: self)
                      switch roles[t] {
                      case .stick: stickThumb = p
                      case .look(let id): onLook?(1, id, p.x / bounds.width, p.y / bounds.height, bounds.width, bounds.height)
                      default: break
                      }
                  }
                  publish()
              }

              private func finish(_ touches: Set<UITouch>, cancelled: Bool) {
                  for t in touches {
                      let p = t.location(in: self)
                      switch roles.removeValue(forKey: t) {
                      case .button(let i): pressed.remove(i)
                      case .stick: stickCenter = nil; stickThumb = nil
                      case .look(let id):
                          onLook?(cancelled ? 3 : 2, id, p.x / bounds.width, p.y / bounds.height, bounds.width, bounds.height)
                      case .none: break
                      }
                  }
                  publish()
              }
              override func touchesEnded(_ touches: Set<UITouch>, with event: UIEvent?) { finish(touches, cancelled: false) }
              override func touchesCancelled(_ touches: Set<UITouch>, with event: UIEvent?) { finish(touches, cancelled: true) }

              override func draw(_ rect: CGRect) {
                  guard let ctx = UIGraphicsGetCurrentContext() else { return }
                  let attrs: [NSAttributedString.Key: Any] = [.font: UIFont.boldSystemFont(ofSize: 15), .foregroundColor: UIColor.white]
                  for (i, b) in buttons.enumerated() {
                      let c = center(b)
                      let r = CGRect(x: c.x - b.radius, y: c.y - b.radius, width: b.radius * 2, height: b.radius * 2)
                      ctx.setFillColor(UIColor.white.withAlphaComponent(pressed.contains(i) ? 0.45 : 0.18).cgColor)
                      ctx.fillEllipse(in: r)
                      ctx.setStrokeColor(UIColor.white.withAlphaComponent(0.5).cgColor)
                      ctx.strokeEllipse(in: r)
                      let size = (b.label as NSString).size(withAttributes: attrs)
                      (b.label as NSString).draw(at: CGPoint(x: c.x - size.width / 2, y: c.y - size.height / 2), withAttributes: attrs)
                  }
                  if let c = stickCenter, let t = stickThumb {
                      ctx.setStrokeColor(UIColor.white.withAlphaComponent(0.4).cgColor)
                      ctx.strokeEllipse(in: CGRect(x: c.x - stickRadius, y: c.y - stickRadius, width: stickRadius * 2, height: stickRadius * 2))
                      ctx.setFillColor(UIColor.white.withAlphaComponent(0.4).cgColor)
                      ctx.fillEllipse(in: CGRect(x: t.x - 26, y: t.y - 26, width: 52, height: 52))
                  }
              }
          }
          BO2EOF
          cat > ios/Native/BO2-Bridging-Header.h <<'BO2EOF'
          #import "Bo2Bridge.h"
          BO2EOF
          cat > ios/Native/Bo2Bridge.h <<'BO2EOF'
          #import <Foundation/Foundation.h>
          #import <QuartzCore/QuartzCore.h>

          NS_ASSUME_NONNULL_BEGIN

          /// Ponte entre o app Swift e o motor C++ (equivale às funções JNI nativeConfigureGame / nativeTouchState / nativeTouchLook do Android).
          @interface Bo2Bridge : NSObject
          + (BOOL)runtimeAvailable;
          + (BOOL)configureWithGamePath:(NSString *)gamePath filesPath:(NSString *)filesPath;
          + (void)startWithMetalLayer:(CAMetalLayer *)layer;
          + (void)setTouchButtons:(int)buttons lt:(int)lt rt:(int)rt lx:(int)lx ly:(int)ly rx:(int)rx ry:(int)ry;
          + (void)touchLookAction:(int)action pointer:(int)pointer x:(float)x y:(float)y width:(float)width height:(float)height;
          + (void)stop;
          @end

          NS_ASSUME_NONNULL_END
          BO2EOF
          cat > ios/Native/bo2_ios_api.h <<'BO2EOF'
          // API C entre a ponte Objective-C++ e o motor. Implementação: bo2_ios_entry.cpp
          #pragma once
          #ifdef __cplusplus
          extern "C" {
          #endif
          int  bo2_ios_runtime_available(void);
          int  bo2_ios_configure(const char* game_path, const char* files_path);
          void bo2_ios_start(void* metal_layer);
          void bo2_ios_touch_state(int buttons, int lt, int rt, int lx, int ly, int rx, int ry);
          void bo2_ios_touch_look(int action, int pointer, float x, float y, float width, float height);
          void bo2_ios_stop(void);
          #ifdef __cplusplus
          }
          #endif
          BO2EOF
          cat > ios/Native/Bo2Bridge.mm <<'BO2EOF'
          #import "Bo2Bridge.h"
          #include "bo2_ios_api.h"

          @implementation Bo2Bridge
          + (BOOL)runtimeAvailable { return bo2_ios_runtime_available() != 0; }
          + (BOOL)configureWithGamePath:(NSString *)gamePath filesPath:(NSString *)filesPath {
            return bo2_ios_configure(gamePath.fileSystemRepresentation, filesPath.fileSystemRepresentation) != 0;
          }
          + (void)startWithMetalLayer:(CAMetalLayer *)layer { bo2_ios_start((__bridge void *)layer); }
          + (void)setTouchButtons:(int)b lt:(int)lt rt:(int)rt lx:(int)lx ly:(int)ly rx:(int)rx ry:(int)ry {
            bo2_ios_touch_state(b, lt, rt, lx, ly, rx, ry);
          }
          + (void)touchLookAction:(int)a pointer:(int)p x:(float)x y:(float)y width:(float)w height:(float)h {
            bo2_ios_touch_look(a, p, x, y, w, h);
          }
          + (void)stop { bo2_ios_stop(); }
          @end
          BO2EOF
          cat > ios/Native/bo2_ios_entry.cpp <<'BO2EOF'
          // Ponto de entrada nativo do iOS. Ainda é um STUB: o motor (SDK ReXGlue + código recompilado do
          // seu BO2 + renderizador Vulkan sobre MoltenVK) NÃO está ligado a este alvo.
          //
          // Mapa do que falta, com o equivalente no Android (android/game/entry.cpp):
          //   bo2_ios_configure   <- nativeConfigureGame: o Android recebe file descriptors do SAF; no iOS dá para usar
          //                          caminhos diretos enquanto o acesso security-scoped estiver aberto
          //                          (content_mount.cpp precisa aceitar caminhos em vez de fds).
          //   bo2_ios_start       <- thread do jogo: chamar o __imp__xstart / bo2zm_app com SDL3 (ou direto com o CAMetalLayer)
          //                          e criar a instância Vulkan via MoltenVK. Trocar rex::memory::AndroidInitialize e
          //                          rex::thread::AndroidInitialize pelos equivalentes de iOS.
          //   bo2_ios_touch_state <- nativeTouchState: guardar em bo2zm::android::TouchState (android/game/touch_state.h,
          //                          C++ puro, reaproveitável) e ler no driver de input via FillTouchGamepad.
          //   bo2_ios_touch_look  <- nativeTouchLook: bo2zm::android::RelativeTouch().Touch(...) (touch_look.h, reaproveitável).
          #include "bo2_ios_api.h"

          #if BO2_IOS_HAS_RUNTIME
          #error "Implemente a ligação com o motor aqui (veja o mapa acima e ios/README.md)."
          #else
          extern "C" {
          int  bo2_ios_runtime_available(void) { return 0; }
          int  bo2_ios_configure(const char*, const char*) { return 0; }
          void bo2_ios_start(void*) {}
          void bo2_ios_touch_state(int, int, int, int, int, int, int) {}
          void bo2_ios_touch_look(int, int, float, float, float, float) {}
          void bo2_ios_stop(void) {}
          }
          #endif
          BO2EOF
      - name: Ferramentas
        run: brew install xcodegen
      - name: Gerar projeto Xcode
        working-directory: ios
        run: xcodegen generate
      - name: Compilar (sem assinatura)
        working-directory: ios
        run: >-
          xcodebuild -project BO2iOS.xcodeproj -scheme BO2iOS -configuration Release
          -sdk iphoneos -destination 'generic/platform=iOS' -derivedDataPath build
          CODE_SIGNING_ALLOWED=NO CODE_SIGNING_REQUIRED=NO CODE_SIGN_IDENTITY="" build
      - name: Empacotar IPA
        working-directory: ios
        run: |
          APP="$(find build/Build/Products -maxdepth 2 -name '*.app' -path '*iphoneos*' | head -n1)"
          [ -d "$APP" ] || { echo "ERRO: .app nao encontrado"; exit 1; }
          mkdir -p build/ipa/Payload
          cp -R "$APP" build/ipa/Payload/
          (cd build/ipa && zip -qry ../BO2iOS.ipa Payload)
      - uses: actions/upload-artifact@v4
        with:
          name: BO2iOS-ipa
          path: ios/build/BO2iOS.ipa
