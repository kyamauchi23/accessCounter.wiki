# Spring Security
主に Web アプリケーションにセキュリティの機能を追加するフレームワーク。

CSRFやセッション固定化攻撃など、良く知られた様々な攻撃に対する保護機能を提供してくれる。

## 基本機能
- 認証機能:正規のユーザーであるか確認する機能
  - 例）ID,Passで正常ログイン後、認証済のユーザーに表示する画面へアクセス可能

- 認可機能:ユーザー毎にアクセスを制御する機能
  - 例）一般、管理と２種類のユーザーがいた時、一般ユーザーは管理者機能の画面にはアクセスが出来ない

[参考サイト](https://xtech.nikkei.com/it/article/COLUMN/20081125/319847/)

## 強化機能
- セッション管理:セッションのライフサイクルや二重ログイン防止などの機能があります。

- セキュリティ用ヘッダ:frame-optionsなどセキュリティに関連するレスポンスヘッダをコントロールします。

- CSRF対策機能:クロスサイトリクエストフォージェリ攻撃対策機能。

- ファイアウォール機能:不正なURLなどのチェック機能。


## pom.xml
```
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-security</artifactId>
        </dependency>
```

## Beanの定義
```
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;

@Configuration
@EnableWebSecurity  //  (1) Spring Securityを使うための設定
public class WebBasicAuthSecurityConfiguration extends WebSecurityConfigurerAdapter {

    @Override
    public void configure(WebSecurity web) throws Exception {
        //  (2) 主に全体に対するセキュリティ設定を行う
        //  web.ignoring().antMatchers("/css/**","/js/**","/images/**");
    }

    @Override
    protected void configure(HttpSecurity http) throws Exception {
        //  (3) 主にURLごとに異なるセキュリティ設定を行う
    }

    @Override
    protected void configure(AuthenticationManagerBuilder auth) throws Exception {
        //  (4) 主に認証方法の実装の設定を行う
    }
}
```

(2)pringSecurityの制限を無視してほしい場所の指定をします
- 例： 静的ファイルなどを置いている場所、ロゴとか

[参考サイト](https://codezine.jp/article/detail/11703)