### 環境構築の順序

ファイルを作成
```
touch Dockerfile
```
```
touch docker-compose.yml
```
```
touch Gemfile
```


[ Dockerfile ]
```Dockerfile
FROM ruby:3.2.3

RUN curl -sS https://dl.yarnpkg.com/debian/pubkey.gpg | apt-key add - \
  && echo "deb https://dl.yarnpkg.com/debian/ stable main" | tee /etc/apt/sources.list.d/yarn.list \
  && apt-get update -qq \
  && apt-get install -y build-essential nodejs yarn libvips

WORKDIR /app
COPY Gemfile* /app/
RUN bundle config --local set path 'vendor/bundle' \
  && bundle install

ENV LANG C.UTF-8
ENV TZ Asia/Tokyo
ENV NODE_VERSION=19
RUN curl -sL https://deb.nodesource.com/setup_${NODE_VERSION}.x | bash - \
```

[ docker-compose.yml ]
```yml
services:
  db:
    image: postgres
    volumes:
      - ./db/postgres_data:/var/lib/postgresql/data
    environment:
      POSTGRES_PASSWORD: password
  web:
    build: .
    command: >
        /bin/sh -c '
          rm /app/tmp/pids/server.pid &&
          yarn build:compose-up || (echo "\nSkipping build:compose-up because the script is not defined in package.json." &&
          echo "Define like this as follows:" &&
          echo "\"build:compose-up\": \"esbuild app/javascript/application.js --bundle --outdir=app/assets/builds\"\n") &&
          yarn build:compose-up:css || (echo "\nSkipping build:compose-up:css because the script is not defined in package.json." &&
          echo "Define like this as follows:" &&
          echo "\"build:compose-up:css\": \"build:compose-up:css\": \"tailwindcss -o ./app/assets/builds/application.css\"\n") &&
          bundle exec rails s -p 3000 -b "0.0.0.0"'
    volumes:
      - .:/app
      - bundle_data:/app/vendor/bundle
    environment:
      - NODE_ENV=development
      - CSS_ENV=development
    ports:
      - "3000:3000"
    depends_on:
      - db
volumes:
  postgres_data:
  bundle_data:
  node_modules:
```

- NODE_ENV=development
- CSS_ENV=development
これは後で package.json に書く. (本当はすべて自動化したいが現段階ではやり方をしらない)

[ Gemfile ]
```rb
source 'https://rubygems.org'

gem 'rails', '~> 7.1.2'
```

コマンド実行して rails new
```
docker compose run web rails new . --force --database=postgresql --javascript=esbuild --css=tailwind --skip-docker --skip-test
```

#### ファイルを編集、設定

[ config/database.yml ] 21行目に追加
```yml
default: &default
(~) 
  username: postgres
  password: password
  host: db
```

[ package.json ]
```diff
{
  "name": "app",
  "private": true,
  "dependencies": {
    "@hotwired/stimulus": "^3.2.2",
    "@hotwired/turbo-rails": "^8.0.4",
    "autoprefixer": "^10.4.19",
    "esbuild": "^0.20.2",
    "postcss": "^8.4.38",
    "tailwindcss": "^3.4.3"
  },
  scripts{
+   "build:dev": "esbuild app/javascript/application.js --bundle --outdir=app/assets/builds --watch",
+   "build:prod": "esbuild app/javascript/application.js --bundle --outdir=app/assets/builds --minify",
+   "build:css-dev": "tailwindcss -o ./app/assets/builds/application.css --watch",
+   "build:css-prod": "tailwindcss -o ./app/assets/builds/application.css --minify",

+   "build": "if [ \"$NODE_ENV\" = \"production\" ]; then yarn run build:prod; else yarn run build:dev; fi",
+   "build:css": "if [ \"$CSS_ENV\" = \"production\" ]; then yarn run build:css-prod; else yarn run build:css-dev; fi" 
  }
}
```

#### その他
.gitignore に db/postgres、.gitignore 等を追加

---