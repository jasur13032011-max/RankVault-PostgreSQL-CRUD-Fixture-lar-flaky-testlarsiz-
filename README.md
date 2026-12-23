# RankVault-PostgreSQL-CRUD-Fixture-lar-flaky-testlarsiz-
**RankVault** loyihasida **PostgreSQL** bazasi, **ID bo‘yicha CRUD** (`GET /scores`, `GET /scores/<int:score_id>`, `DELETE /scores/<int:score_id>` hamda avvalgi `POST /scores`) va **izolyatsiyalangan pytest fixture’lar** (`TEST_DATABASE_URL` + `autouse=True` `clean_tables`) orqali *flaky* (tasodifiy yiqiladigan) testlarsiz ishlash tartibi.

---

### Loyiha tuzilmasi

```text
rankvault/
├── app/
│   ├── __init__.py
│   ├── models.py
│   └── routes.py
└── tests/
    ├── conftest.py
    └── test_scores.py

```

---

### 1. Ilova va marshrutlar (`app/__init__.py`, `app/models.py`, `app/routes.py`)

`TEST_DATABASE_URL` yoki asosiy `DATABASE_URL` orqali PostgreSQL’ga ulanadigan konfiguratsiya va `id` asosidagi endpoint’lar:

```python
# app/models.py
from flask_sqlalchemy import SQLAlchemy

db = SQLAlchemy()


class Score(db.Model):
    __tablename__ = "scores"

    id = db.Column(db.Integer, primary_key=True)
    player = db.Column(db.String(80), nullable=False)
    points = db.Column(db.Integer, nullable=False)

    def to_dict(self):
        return {
            "id": self.id,
            "player": self.player,
            "points": self.points,
        }

```

```python
# app/__init__.py
import os
from flask import Flask
from .models import db
from .routes import scores_bp


def create_app(test_config=None):
    app = Flask(__name__)
    database_url = os.getenv(
        "DATABASE_URL",
        "postgresql+psycopg://postgres:postgres@localhost:5432/rankvault",
    )
    app.config.from_mapping(
        SQLALCHEMY_DATABASE_URI=database_url,
        SQLALCHEMY_TRACK_MODIFICATIONS=False,
    )
    if test_config:
        app.config.update(test_config)

    db.init_app(app)
    app.register_blueprint(scores_bp)

    with app.app_context():
        db.create_all()

    return app

```

```python
# app/routes.py
from flask import Blueprint, jsonify, request
from .models import Score, db

scores_bp = Blueprint("scores", __name__)


@scores_bp.post("/scores")
def create_score():
    payload = request.get_json(silent=True) or {}
    player = payload.get("player")
    points = payload.get("points")

    if not player or not isinstance(player, str) or not player.strip():
        return jsonify({"error": "player is required"}), 400

    if isinstance(points, bool) or not isinstance(points, int):
        return jsonify({"error": "points must be an integer"}), 400

    score = Score(player=player.strip(), points=points)
    db.session.add(score)
    db.session.commit()

    return jsonify(score.to_dict()), 201


@scores_bp.get("/scores")
def list_scores():
    scores = Score.query.order_by(Score.points.desc(), Score.id.asc()).all()
    return jsonify([score.to_dict() for score in scores]), 200


@scores_bp.get("/scores/<int:score_id>")
def get_score(score_id):
    score = db.session.get(Score, score_id)
    if score is None:
        return jsonify({"error": "score not found"}), 404

    return jsonify(score.to_dict()), 200


@scores_bp.delete("/scores/<int:score_id>")
def delete_score(score_id):
    score = db.session.get(Score, score_id)
    if score is None:
        return jsonify({"error": "score not found"}), 404

    db.session.delete(score)
    db.session.commit()
    return "", 204

```

---

### 2. `tests/conftest.py` — `TEST_DATABASE_URL` va `autouse=True` `clean_tables`

Har bir test alohida **PostgreSQL test bazasi** (`TEST_DATABASE_URL`) bilan ishlaydi. `clean_tables` fixture’i `autouse=True` va `yield`’dan keyin `TRUNCATE` bajarishi tufayli testlar tartibidan qat’i nazar bir-biriga ta’sir qilmaydi.

```python
# tests/conftest.py
import os
import pytest
from sqlalchemy import text
from app import create_app, db


@pytest.fixture(scope="session")
def app():
    test_db_url = os.getenv(
        "TEST_DATABASE_URL",
        "postgresql+psycopg://postgres:postgres@localhost:5432/rankvault_test",
    )
    flask_app = create_app(
        {
            "TESTING": True,
            "SQLALCHEMY_DATABASE_URI": test_db_url,
            "SQLALCHEMY_TRACK_MODIFICATIONS": False,
        }
    )
    with flask_app.app_context():
        db.create_all()
        yield flask_app
        db.session.remove()
        db.drop_all()


@pytest.fixture
def client(app):
    return app.test_client()


@pytest.fixture(autouse=True)
def clean_tables(app):
    yield
    with app.app_context():
        db.session.remove()
        db.session.execute(text("TRUNCATE TABLE scores RESTART IDENTITY CASCADE;"))
        db.session.commit()

```

> `RESTART IDENTITY` PostgreSQL’da `id` ketma-ketligini (`SERIAL` / `IDENTITY`) ham qayta tiklaydi, natijada testlar ketma-ket yoki qayta-qayta ishga tushirilganda `id` qiymatlari bashorat qilinadigan bo‘ladi.

---

### 3. Testlar (`tests/test_scores.py`)

`POST /scores`, `GET /scores`, `GET /scores/<id>` va `DELETE /scores/<id>` endpoint’larini tekshiruvchi testlar:

```python
# tests/test_scores.py
import pytest
from app.models import Score


@pytest.mark.parametrize(
    "payload",
    [
        {"player": "ali", "points": 150},
        {"player": "malika", "points": 620},
    ],
)
def test_post_and_get_score_by_id(client, payload):
    create_res = client.post("/scores", json=payload)
    assert create_res.status_code == 201
    created = create_res.get_json()
    score_id = created["id"]

    get_res = client.get(f"/scores/{score_id}")
    assert get_res.status_code == 200
    assert get_res.get_json() == {
        "id": score_id,
        "player": payload["player"],
        "points": payload["points"],
    }


def test_get_scores_returns_sorted_list(client):
    client.post("/scores", json={"player": "ali", "points": 100})
    client.post("/scores", json={"player": "malika", "points": 500})
    client.post("/scores", json={"player": "jasur", "points": 300})

    res = client.get("/scores")
    assert res.status_code == 200
    players = [row["player"] for row in res.get_json()]
    assert players == ["malika", "jasur", "ali"]


def test_get_score_by_id_not_found(client):
    res = client.get("/scores/999999")
    assert res.status_code == 404
    assert res.get_json() == {"error": "score not found"}


def test_delete_score_by_id(client):
    first = client.post("/scores", json={"player": "ali", "points": 200}).get_json()
    second = client.post("/scores", json={"player": "malika", "points": 400}).get_json()

    del_res = client.delete(f"/scores/{first['id']}")
    assert del_res.status_code == 204
    assert del_res.data == b""

    assert client.get(f"/scores/{first['id']}").status_code == 404
    assert client.get(f"/scores/{second['id']}").status_code == 200
    assert Score.query.count() == 1

```

---

### 4. Ishga tushirish va barqarorlikni tekshirish

Alohida test bazasini ko‘rsatib, testlarni ketma-ket (masalan, `pytest-repeat` o‘rnatilgan bo‘lsa `--count=3` bilan yoki oddiy takroriy ishga tushirish orqali) sinab ko‘ring:

```bash
export TEST_DATABASE_URL="postgresql+psycopg://postgres:postgres@localhost:5432/rankvault_test"

# Agar pytest-repeat o'rnatilgan bo'lsa:
pytest --count=3

# Standart pytest bilan qayta-qayta tekshirish:
pytest && pytest && pytest

```
**RankVault** loyihasida mavjud yozuvning `points` qiymatini yangilash uchun `PATCH /scores/<int:score_id>` endpoint’ini **TDD (RED → GREEN → REFACTOR)** sikli va avvalgi PostgreSQL + `clean_tables` fixture’lari asosida yozish.

---

### 1-bosqich: RED — Ballni yangilash, topilmagan ID va noto‘g‘ri `points` uchun test yozing

`tests/test_scores.py` fayliga **triangulation** (har xil `score_id` va `points` qiymatlari), `404 Not Found` (mavjud bo‘lmagan ID) hamda `400 Bad Request` (noto‘g‘ri `points` turi) testlarini qo‘shing:

```python
# tests/test_scores.py (davomi)


@pytest.mark.parametrize(
    "initial_points, new_points",
    [
        (120, 450),
        (800, 350),
    ],
)
def test_patch_score_updates_points_by_id(client, initial_points, new_points):
    created = client.post(
        "/scores", json={"player": "ali", "points": initial_points}
    ).get_json()
    score_id = created["id"]

    res = client.patch(f"/scores/{score_id}", json={"points": new_points})

    assert res.status_code == 200
    data = res.get_json()
    assert data == {
        "id": score_id,
        "player": "ali",
        "points": new_points,
    }


def test_patch_score_returns_404_when_not_found(client):
    res = client.patch("/scores/999999", json={"points": 250})

    assert res.status_code == 404
    assert res.get_json() == {"error": "score not found"}


@pytest.mark.parametrize("bad_points", ["100", True, None, {}])
def test_patch_score_rejects_invalid_points(client, bad_points):
    created = client.post(
        "/scores", json={"player": "malika", "points": 200}
    ).get_json()

    res = client.patch(f"/scores/{created['id']}", json={"points": bad_points})

    assert res.status_code == 400
    assert Score.query.get(created["id"]).points == 200

```

Testlarni ishga tushiring — `PATCH` marshruti hali qo‘shilmagani sababli `405 Method Not Allowed` bilan **yiqiladi (RED)**:

```bash
pytest
git add tests/test_scores.py
git commit -m "test(red): add tests for PATCH /scores/<int:score_id>"

```

---

### 2-bosqich: GREEN — `PATCH /scores/<int:score_id>` endpoint’ini yozing

`app/routes.py` fayliga `PATCH /scores/<int:score_id>` marshrutini qo‘shing. Yozuv topilmasa `404`, `points` butun son (`int`, `bool` emas) bo‘lmasa `400` qaytariladi, aks holda bazadagi qiymat yangilanadi:

```python
# app/routes.py
from flask import Blueprint, jsonify, request
from .models import Score, db

scores_bp = Blueprint("scores", __name__)


def _validate_points(points):
    return not isinstance(points, bool) and isinstance(points, int)


@scores_bp.post("/scores")
def create_score():
    payload = request.get_json(silent=True) or {}
    player = payload.get("player")
    points = payload.get("points")

    if not player or not isinstance(player, str) or not player.strip():
        return jsonify({"error": "player is required"}), 400

    if not _validate_points(points):
        return jsonify({"error": "points must be an integer"}), 400

    score = Score(player=player.strip(), points=points)
    db.session.add(score)
    db.session.commit()

    return jsonify(score.to_dict()), 201


@scores_bp.get("/scores")
def list_scores():
    scores = Score.query.order_by(Score.points.desc(), Score.id.asc()).all()
    return jsonify([score.to_dict() for score in scores]), 200


@scores_bp.get("/scores/<int:score_id>")
def get_score(score_id):
    score = db.session.get(Score, score_id)
    if score is None:
        return jsonify({"error": "score not found"}), 404

    return jsonify(score.to_dict()), 200


@scores_bp.patch("/scores/<int:score_id>")
def update_score_points(score_id):
    score = db.session.get(Score, score_id)
    if score is None:
        return jsonify({"error": "score not found"}), 404

    payload = request.get_json(silent=True) or {}
    points = payload.get("points")
    if not _validate_points(points):
        return jsonify({"error": "points must be an integer"}), 400

    score.points = points
    db.session.commit()

    return jsonify(score.to_dict()), 200


@scores_bp.delete("/scores/<int:score_id>")
def delete_score(score_id):
    score = db.session.get(Score, score_id)
    if score is None:
        return jsonify({"error": "score not found"}), 404

    db.session.delete(score)
    db.session.commit()
    return "", 204

```

Testlarni qayta ishga tushiring — barchasi **o‘tishi (GREEN)** kerak:

```bash
pytest
git add app/routes.py
git commit -m "feat(green): implement PATCH /scores/<int:score_id> endpoint"

```

---

### 3-bosqich: REFACTOR — Yangilangan balldan keyin reyting tartibini tekshiring

`PATCH` orqali ball o‘zgarganda `GET /scores` reytingi ham yangi tartibda qaytishini test bilan mustahkamlang:

```python
# tests/test_scores.py (davomi)


def test_patch_score_updates_leaderboard_order(client):
    ali = client.post("/scores", json={"player": "ali", "points": 100}).get_json()
    client.post("/scores", json={"player": "malika", "points": 300})

    res = client.patch(f"/scores/{ali['id']}", json={"points": 500})
    assert res.status_code == 200

    leaderboard = client.get("/scores").get_json()
    assert [row["player"] for row in leaderboard] == ["ali", "malika"]

```

```bash
pytest
git add tests/test_scores.py
git commit -m "refactor: verify leaderboard order updates after PATCH /scores/<id>"

```
**RankVault** testlarini har xil tartibda (`random`, teskari yoki aralashtirilgan) ishga tushirganda ham *flaky* holatlarsiz barqaror ishlashini tekshirish uchun `pytest.ini` sozlamalari, `conftest.py` izolyatsiya kafolatlari va tartibga bog‘liq bo‘lmagan qo‘shimcha testlar.

---

### 1. `pytest.ini` — Test tartibini aralashtirish va qat’iy sozlamalar

Loyiha ildizida `pytest.ini` faylini yarating. Agar `pytest-randomly` o‘rnatilgan bo‘lsa, har ishga tushirilganda testlar avtomatik aralashtiriladi (`--randomly-seed` orqali muayyan seed’ni takrorlash ham mumkin):

```ini
# pytest.ini
[pytest]
testpaths = tests
addopts = -ra --strict-markers

```

Testlarni tasodifiy tartibda ishga tushirish uchun (masalan, `pytest-randomly` bilan):

```bash
# Tasodifiy tartibda ishga tushirish
pytest --randomly-seed=random

# Ma'lum bir seed bilan qayta tekshirish (masalan, seed=42)
pytest --randomly-seed=42

```

> Agar `pytest-randomly` o‘rnatilmagan bo‘lsa, `pytest` ichida `monkeypatch` yoki `random.Random(seed)` yordamida test ma’lumotlari va kutilgan tartibni deterministik aralashtirib tekshirish mumkin — bu qo‘shimcha plagin talab qilmaydi.

---

### 2. `tests/conftest.py` — Har test uchun toza baza va sessiya holati

`clean_tables` fixture’i har bir testdan **oldin ham, keyin ham** (`yield`’ning ikki tomonida) session’ni tozalab, `scores` jadvalini `TRUNCATE ... RESTART IDENTITY CASCADE` qiladi. Shunda oldingi testda yarim qolgan yoki kommit qilingan yozuvlar keyingi testga o‘tmaydi.

```python
# tests/conftest.py
import os
import pytest
from sqlalchemy import text
from app import create_app, db


def _reset_scores_table():
    db.session.remove()
    db.session.execute(text("TRUNCATE TABLE scores RESTART IDENTITY CASCADE;"))
    db.session.commit()


@pytest.fixture(scope="session")
def app():
    test_db_url = os.getenv(
        "TEST_DATABASE_URL",
        "postgresql+psycopg://postgres:postgres@localhost:5432/rankvault_test",
    )
    flask_app = create_app(
        {
            "TESTING": True,
            "SQLALCHEMY_DATABASE_URI": test_db_url,
            "SQLALCHEMY_TRACK_MODIFICATIONS": False,
        }
    )
    with flask_app.app_context():
        db.create_all()
        yield flask_app
        db.session.remove()
        db.drop_all()


@pytest.fixture
def client(app):
    return app.test_client()


@pytest.fixture(autouse=True)
def clean_tables(app):
    with app.app_context():
        _reset_scores_table()
        yield
        _reset_scores_table()

```

---

### 3. `tests/test_order_independence.py` — Tartibga bog‘liq emasligini tekshiruvchi testlar

Quyidagi testlar **kirish yozuvlari har xil tartibda `POST` qilinganda ham** `GET /scores` doimo bir xil reyting tartibini qaytarishini, hamda har bir test boshlanishida baza bo‘sh holatda ekanligini tekshiradi:

```python
# tests/test_order_independence.py
import random
import pytest
from app.models import Score


@pytest.mark.parametrize("seed", [1, 7, 42, 99])
def test_leaderboard_order_independent_of_insert_order(client, seed):
    rng = random.Random(seed)
    base_entries = [
        {"player": "sardor", "points": 900},
        {"player": "malika", "points": 650},
        {"player": "jasur", "points": 400},
        {"player": "ali", "points": 150},
    ]
    shuffled = list(base_entries)
    rng.shuffle(shuffled)

    for entry in shuffled:
        res = client.post("/scores", json=entry)
        assert res.status_code == 201

    response = client.get("/scores")
    assert response.status_code == 200

    actual = [(row["player"], row["points"]) for row in response.get_json()]
    expected = [
        ("sardor", 900),
        ("malika", 650),
        ("jasur", 400),
        ("ali", 150),
    ]
    assert actual == expected


def test_fresh_database_at_start_of_each_test(client):
    assert Score.query.count() == 0
    assert client.get("/scores").get_json() == []

    created = client.post("/scores", json={"player": "zafar", "points": 520}).get_json()
    assert created["id"] == 1

```

---

### 4. Ko‘p martalik va aralashtirilgan ishga tushirish tekshiruvi

```bash
export TEST_DATABASE_URL="postgresql+psycopg://postgres:postgres@localhost:5432/rankvault_test"

# Bir nechta ketma-ket ishga tushirish orqali barqarorlikni sinash
for i in 1 2 3; do
  echo "Run #$i"
  pytest || exit 1
done

```
**RankVault** loyihasi uchun **PostgreSQL** servisi bilan ishlaydigan **GitHub Actions** test workflow’i: har bir pull request yoki `main` branch’ga yuborilgan kodda alohida test bazasini (`rankvault_test`) ishga tushiradi, `pg_isready` bilan baza tayyorligini kutadi va `pytest` testlarini barqaror ishga tushiradi.

---

### 1. Workflow fayli (`.github/workflows/tests.yml`)

```yaml
name: RankVault Tests

on:
  push:
    branches: ["main"]
  pull_request:
    branches: ["main"]

jobs:
  test:
    runs-on: ubuntu-latest

    env:
      TEST_DATABASE_URL: postgresql+psycopg://postgres:postgres@localhost:5432/rankvault_test

    services:
      postgres:
        image: postgres:16
        env:
          POSTGRES_USER: postgres
          POSTGRES_PASSWORD: postgres
          POSTGRES_DB: rankvault_test
        ports:
          - 5432:5432
        options: >-
          --health-cmd pg_isready
          --health-interval 5s
          --health-timeout 5s
          --health-retries 10

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"
          cache: "pip"

      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt
          pip install pytest

      - name: Wait for PostgreSQL
        run: pg_isready -h localhost -p 5432 -U postgres

      - name: Run pytest suite
        run: pytest

```

---

### 2. Muhim jihatlar

* **Alohida `TEST_DATABASE_URL`:** `env` bo‘limida `TEST_DATABASE_URL` ko‘rsatilgan — bu avvalgi `tests/conftest.py` sozlamasidagi `os.getenv("TEST_DATABASE_URL", ...)` bilan to‘g‘ridan-to‘g‘ri mos keladi.
* **Healthcheck (`pg_isready`):** PostgreSQL konteyneri to‘liq tayyor bo‘lmaguncha `pytest` ishga tushmaydi; bu CI muhitidagi *flaky* ulanish xatolarining oldini oladi.
* **Izolyatsiya:** `conftest.py` ichidagi `autouse=True` `clean_tables` fixture’i har bir testdan so‘ng `scores` jadvalini tozalaydi, shuning uchun CI’da testlar qayta-qayta ishga tushirilganda ham izolyatsiya saqlanadi.

---

### 3. Loyiha papka tuzilmasi

```text
rankvault/
├── .github/
│   └── workflows/
│       └── tests.yml
├── app/
│   ├── __init__.py
│   ├── models.py
│   └── routes.py
└── tests/
    ├── conftest.py
    ├── test_order_independence.py
    └── test_scores.py

```
**RankVault** loyihasida `player` va `points` maydonlarini to‘liq almashtirish (`PUT`) uchun `PUT /scores/<int:score_id>` endpoint’ini **TDD (RED → GREEN → REFACTOR)** sikli asosida yozish. `PATCH`’dan farqli ravishda `PUT` ikkala maydonni (`player` va `points`) ham majburiy tekshiradi va yangilaydi.

---

### 1-bosqich: RED — To‘liq yangilash, `404` va noto‘g‘ri maydonlar uchun test yozing

`tests/test_scores.py` fayliga **triangulation** testi (har xil yangi `player` va `points` qiymatlari), mavjud bo‘lmagan ID uchun `404` testi hamda maydonlardan biri yoki turi noto‘g‘ri bo‘lganda `400` testini qo‘shing:

```python
# tests/test_scores.py (davomi)


@pytest.mark.parametrize(
    "updated_payload",
    [
        {"player": "sardor", "points": 750},
        {"player": "laylo", "points": 95},
    ],
)
def test_put_score_replaces_player_and_points(client, updated_payload):
    created = client.post(
        "/scores", json={"player": "ali", "points": 200}
    ).get_json()
    score_id = created["id"]

    res = client.put(f"/scores/{score_id}", json=updated_payload)

    assert res.status_code == 200
    assert res.get_json() == {
        "id": score_id,
        "player": updated_payload["player"],
        "points": updated_payload["points"],
    }


def test_put_score_returns_404_when_not_found(client):
    res = client.put("/scores/999999", json={"player": "ali", "points": 300})

    assert res.status_code == 404
    assert res.get_json() == {"error": "score not found"}


@pytest.mark.parametrize(
    "invalid_payload",
    [
        {"player": "ali"},
        {"points": 300},
        {"player": "", "points": 300},
        {"player": "ali", "points": "300"},
    ],
)
def test_put_score_rejects_incomplete_or_invalid_payload(client, invalid_payload):
    created = client.post(
        "/scores", json={"player": "malika", "points": 400}
    ).get_json()

    res = client.put(f"/scores/{created['id']}", json=invalid_payload)

    assert res.status_code == 400
    saved = Score.query.get(created["id"])
    assert saved.player == "malika"
    assert saved.points == 400

```

Testlarni ishga tushiring — `PUT` marshruti hali mavjud emasligi sababli `405 Method Not Allowed` bilan **yiqiladi (RED)**:

```bash
pytest
git add tests/test_scores.py
git commit -m "test(red): add tests for PUT /scores/<int:score_id>"

```

---

### 2-bosqich: GREEN — `PUT /scores/<int:score_id>` endpoint’ini yozing

`app/routes.py` faylida `player` validatsiyasini umumiy funksiyaga chiqaring va `PUT /scores/<int:score_id>` marshrutini qo‘shing:

```python
# app/routes.py
from flask import Blueprint, jsonify, request
from .models import Score, db

scores_bp = Blueprint("scores", __name__)


def _validate_player(player):
    if not player or not isinstance(player, str) or not player.strip():
        return None, "player is required"
    return player.strip(), None


def _validate_points(points):
    if isinstance(points, bool) or not isinstance(points, int):
        return None, "points must be an integer"
    return points, None


@scores_bp.post("/scores")
def create_score():
    payload = request.get_json(silent=True) or {}
    player, player_err = _validate_player(payload.get("player"))
    if player_err:
        return jsonify({"error": player_err}), 400

    points, points_err = _validate_points(payload.get("points"))
    if points_err:
        return jsonify({"error": points_err}), 400

    score = Score(player=player, points=points)
    db.session.add(score)
    db.session.commit()

    return jsonify(score.to_dict()), 201


@scores_bp.get("/scores")
def list_scores():
    scores = Score.query.order_by(Score.points.desc(), Score.id.asc()).all()
    return jsonify([score.to_dict() for score in scores]), 200


@scores_bp.get("/scores/<int:score_id>")
def get_score(score_id):
    score = db.session.get(Score, score_id)
    if score is None:
        return jsonify({"error": "score not found"}), 404

    return jsonify(score.to_dict()), 200


@scores_bp.put("/scores/<int:score_id>")
def replace_score(score_id):
    score = db.session.get(Score, score_id)
    if score is None:
        return jsonify({"error": "score not found"}), 404

    payload = request.get_json(silent=True) or {}
    player, player_err = _validate_player(payload.get("player"))
    if player_err:
        return jsonify({"error": player_err}), 400

    points, points_err = _validate_points(payload.get("points"))
    if points_err:
        return jsonify({"error": points_err}), 400

    score.player = player
    score.points = points
    db.session.commit()

    return jsonify(score.to_dict()), 200


@scores_bp.patch("/scores/<int:score_id>")
def update_score_points(score_id):
    score = db.session.get(Score, score_id)
    if score is None:
        return jsonify({"error": "score not found"}), 404

    payload = request.get_json(silent=True) or {}
    points, points_err = _validate_points(payload.get("points"))
    if points_err:
        return jsonify({"error": points_err}), 400

    score.points = points
    db.session.commit()

    return jsonify(score.to_dict()), 200


@scores_bp.delete("/scores/<int:score_id>")
def delete_score(score_id):
    score = db.session.get(Score, score_id)
    if score is None:
        return jsonify({"error": "score not found"}), 404

    db.session.delete(score)
    db.session.commit()
    return "", 204

```

Testlarni qayta ishga tushiring — barchasi **o‘tishi (GREEN)** kerak:

```bash
pytest
git add app/routes.py
git commit -m "feat(green): implement PUT /scores/<int:score_id> endpoint"

```

---

### 3-bosqich: REFACTOR — `player` nomidagi ortiqcha bo‘shliqlar tozalanishini tekshiring

`PUT` so‘rovida `player` atrofidagi bo‘shliqlar olib tashlanishini test bilan mustahkamlang:

```python
# tests/test_scores.py (davomi)


def test_put_score_trims_player_whitespace(client):
    created = client.post(
        "/scores", json={"player": "ali", "points": 100}
    ).get_json()

    res = client.put(
        f"/scores/{created['id']}", json={"player": "  temur  ", "points": 550}
    )

    assert res.status_code == 200
    assert res.get_json()["player"] == "temur"
    assert res.get_json()["points"] == 550

```

```bash
pytest
git add tests/test_scores.py
git commit -m "refactor: verify player whitespace trimming in PUT /scores/<id>"

```
`RankVault` loyihasida `PUT` (to‘liq almashtirish) va `PATCH` (qisman yangilash — faqat `points`) endpoint’lari orasidagi xatti-harakat farqlarini tekshiruvchi testlar to‘plami.

### `PUT` va `PATCH` farqi (`RankVault` kontrakti bo‘yicha)

| So‘rov tanasi (JSON) | `PUT /scores/:id` | `PATCH /scores/:id` |
| --- | --- | --- |
| `{"points": 500}` (faqat `points`) | `400 Bad Request` (`player` majburiy) | `200 OK` (`points` yangilanadi, `player` saqlanadi) |
| `{"player": "yangi", "points": 500}` | `200 OK` (`player` ham, `points` ham yangilanadi) | `200 OK` (faqat `points` yangilanadi, `player` o‘zgarmaydi) |
| `{"player": "yangi"}` (faqat `player`) | `400 Bad Request` (`points` majburiy) | `400 Bad Request` (`points` majburiy) |

---

### `tests/test_put_vs_patch.py`

Quyidagi testlar alohida fayl sifatida `tests/conftest.py` ichidagi `client` va `autouse=True` `clean_tables` fixture’lari bilan ishlaydi:

```python
# tests/test_put_vs_patch.py
import pytest
from app.models import Score, db


def test_partial_payload_succeeds_for_patch_but_fails_for_put(client):
    created = client.post(
        "/scores", json={"player": "ali", "points": 150}
    ).get_json()
    score_id = created["id"]

    # PUT to'liq obyekt talab qiladi -> faqat points yuborilsa 400
    put_res = client.put(f"/scores/{score_id}", json={"points": 500})
    assert put_res.status_code == 400

    # Baza o'zgarmagan bo'lishi shart
    unchanged = db.session.get(Score, score_id)
    assert unchanged.player == "ali"
    assert unchanged.points == 150

    # PATCH qisman yangilashni qabul qiladi -> player saqlanib, points yangilanadi
    patch_res = client.patch(f"/scores/{score_id}", json={"points": 500})
    assert patch_res.status_code == 200
    assert patch_res.get_json() == {
        "id": score_id,
        "player": "ali",
        "points": 500,
    }


def test_full_payload_replaces_player_on_put_but_keeps_player_on_patch(client):
    first = client.post(
        "/scores", json={"player": "malika", "points": 200}
    ).get_json()
    second = client.post(
        "/scores", json={"player": "jasur", "points": 200}
    ).get_json()

    # PUT ikkala maydonni ham yangilaydi
    put_res = client.put(
        f"/scores/{first['id']}",
        json={"player": "laylo", "points": 600},
    )
    assert put_res.status_code == 200
    assert put_res.get_json() == {
        "id": first["id"],
        "player": "laylo",
        "points": 600,
    }

    # PATCH faqat points maydonini yangilaydi, player o'zgarmaydi
    patch_res = client.patch(
        f"/scores/{second['id']}",
        json={"player": "boshqa_ism", "points": 600},
    )
    assert patch_res.status_code == 200
    assert patch_res.get_json() == {
        "id": second["id"],
        "player": "jasur",
        "points": 600,
    }


@pytest.mark.parametrize("method", ["put", "patch"])
def test_player_only_payload_rejected_by_both_methods(client, method):
    created = client.post(
        "/scores", json={"player": "sardor", "points": 310}
    ).get_json()
    score_id = created["id"]

    res = getattr(client, method)(
        f"/scores/{score_id}", json={"player": "temur"}
    )

    assert res.status_code == 400
    saved = db.session.get(Score, score_id)
    assert saved.player == "sardor"
    assert saved.points == 310


def test_put_is_idempotent_on_repeated_requests(client):
    created = client.post(
        "/scores", json={"player": "ali", "points": 100}
    ).get_json()
    score_id = created["id"]
    payload = {"player": "zafar", "points": 880}

    first_res = client.put(f"/scores/{score_id}", json=payload)
    second_res = client.put(f"/scores/{score_id}", json=payload)

    assert first_res.status_code == 200
    assert second_res.status_code == 200
    assert first_res.get_json() == second_res.get_json() == {
        "id": score_id,
        "player": "zafar",
        "points": 880,
    }
    assert Score.query.count() == 1

```

---

### Ishga tushirish

```bash
pytest tests/test_put_vs_patch.py -v

```
**RankVault** Flask + PostgreSQL loyihasi uchun `requirements.txt` va `Dockerfile` konfiguratsiyalari.

---

### 1. `requirements.txt`

Ilova (`Flask`, `Flask-SQLAlchemy`, `psycopg[binary]`, `gunicorn`) hamda test muhiti (`pytest`) uchun asosiy paketlar:

```text
Flask==3.1.0
Flask-SQLAlchemy==3.1.1
psycopg[binary]==3.2.4
gunicorn==23.0.0
pytest==8.3.4

```

---

### 2. `Dockerfile`

Kichik hajmli Python muhitida ishlaydigan, `5000` portni ochadigan va Gunicorn WSGI serveri orqali `create_app()` ni ishga tushiradigan `Dockerfile`:

```dockerfile
FROM python:3.12-slim

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

WORKDIR /app

RUN apt-get update && apt-get install -y --no-install-recommends \
    libpq-dev \
    && rm -rf /var/lib/apt/lists/*

COPY requirements.txt .
RUN pip install --no-cache-dir --upgrade pip \
    && pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 5000

CMD ["gunicorn", "--bind", "0.0.0.0:5000", "app:create_app()"]

```

---

### 3. Ishga tushirish misollari

Image’ni yig‘ish va PostgreSQL ulanishi (`DATABASE_URL`) bilan ishga tushirish:

```bash
docker build -t rankvault-api .

docker run --rm -p 5000:5000 \
  -e DATABASE_URL="postgresql+psycopg://postgres:postgres@host.docker.internal:5432/rankvault" \
  rankvault-api

```

Konteyner ichida `pytest` testlarini ishga tushirish:

```bash
docker run --rm \
  -e TEST_DATABASE_URL="postgresql+psycopg://postgres:postgres@host.docker.internal:5432/rankvault_test" \
  rankvault-api pytest

```
**RankVault** Flask API va PostgreSQL servislarini bitta `docker-compose.yml` faylida birlashtirish: ma’lumotlar doimiyligi uchun `pgdata` volume, servis tayyorligini tekshirish uchun `healthcheck` (`pg_isready`) va `5000` port orqali tashqi kirish.

---

### `docker-compose.yml`

```yaml
services:
  db:
    image: postgres:16
    environment:
      POSTGRES_USER: ${POSTGRES_USER:-postgres}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:-postgres}
      POSTGRES_DB: ${POSTGRES_DB:-rankvault}
    ports:
      - "5432:5432"
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U $${POSTGRES_USER:-postgres} -d $${POSTGRES_DB:-rankvault}"]
      interval: 5s
      timeout: 5s
      retries: 10

  api:
    build: .
    environment:
      DATABASE_URL: postgresql+psycopg://${POSTGRES_USER:-postgres}:${POSTGRES_PASSWORD:-postgres}@db:5432/${POSTGRES_DB:-rankvault}
      TEST_DATABASE_URL: postgresql+psycopg://${POSTGRES_USER:-postgres}:${POSTGRES_PASSWORD:-postgres}@db:5432/${POSTGRES_DB:-rankvault}
    ports:
      - "5000:5000"
    depends_on:
      db:
        condition: service_healthy

volumes:
  pgdata:

```

---

### Ishga tushirish va tekshirish

Barcha servislarni fon rejimida yig‘ish va ishga tushirish:

```bash
docker compose up --build -d

```

API konteyneri ichida `pytest` testlarini ishga tushirish:

```bash
docker compose exec api pytest

```

Servislarni to‘xtatish va ma’lumotlar hajmini (`pgdata`) o‘chirish:

```bash
docker compose down -v

```**RankVault** `docker-compose.yml` sozlamasida asosiy baza (`rankvault`) bilan birga alohida `rankvault_test` bazasini ham PostgreSQL birinchi marta ishga tushganda avtomatik yaratish va `TEST_DATABASE_URL` orqali `pytest`’ni aynan `rankvault_test` bazasiga ulash tartibi.

---

### 1. `docker-compose.yml`

PostgreSQL’ning `/docker-entrypoint-initdb.d/` mexanizmi orqali `rankvault_test` bazasi yaratiladi (agar hali mavjud bo‘lmasa). `api` konteynerida esa `DATABASE_URL` asosiy bazaga, `TEST_DATABASE_URL` esa test bazasiga yo‘naltiriladi:

```yaml
services:
  db:
    image: postgres:16
    environment:
      POSTGRES_USER: ${POSTGRES_USER:-postgres}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:-postgres}
      POSTGRES_DB: ${POSTGRES_DB:-rankvault}
      TEST_DB_NAME: ${TEST_DB_NAME:-rankvault_test}
    ports:
      - "5432:5432"
    volumes:
      - pgdata:/var/lib/postgresql/data
      - ./docker/init-test-db.sql:/docker-entrypoint-initdb.d/init-test-db.sql:ro
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U $${POSTGRES_USER:-postgres} -d $${POSTGRES_DB:-rankvault}"]
      interval: 5s
      timeout: 5s
      retries: 10

  api:
    build: .
    environment:
      DATABASE_URL: postgresql+psycopg://${POSTGRES_USER:-postgres}:${POSTGRES_PASSWORD:-postgres}@db:5432/${POSTGRES_DB:-rankvault}
      TEST_DATABASE_URL: postgresql+psycopg://${POSTGRES_USER:-postgres}:${POSTGRES_PASSWORD:-postgres}@db:5432/${TEST_DB_NAME:-rankvault_test}
    ports:
      - "5000:5000"
    depends_on:
      db:
        condition: service_healthy

volumes:
  pgdata:

```

---

### 2. `docker/init-test-db.sql`

`/docker-entrypoint-initdb.d/` papkasidagi `.sql` fayllar PostgreSQL ma’lumotlar katalogi (`pgdata`) ilk bor yaratilayotganda avtomatik bajariladi:

```sql
SELECT 'CREATE DATABASE rankvault_test'
WHERE NOT EXISTS (
    SELECT FROM pg_database WHERE datname = 'rankvault_test'
)\gexec

```

> Eslatma: `/docker-entrypoint-initdb.d/` skriptlari faqat `pgdata` volume bo‘sh bo‘lgan birinchi ishga tushirishda ishlaydi. Agar `pgdata` avval yaratilgan bo‘lsa, yangi bazani yaratish uchun `docker compose down -v` qilib qayta ko‘taring.

---

### 3. `pytest` ni `rankvault_test` bazasiga ulab ishga tushirish

`tests/conftest.py` allaqachon `TEST_DATABASE_URL` o‘qiyotgani sababli `api` konteyneri ichida `pytest` ishga tushirilganda testlar bevosita `rankvault_test` bazasida bajariladi (asosiy `rankvault` bazasiga tegmaydi):

```bash
docker compose down -v
docker compose up --build -d

# Testlarni rankvault_test bazasida ishga tushirish
docker compose exec api pytest

```

Bazalar ro‘yxatini tekshirish:

```bash
docker compose exec db psql -U postgres -l

```**RankVault** `PATCH /scores/<int:score_id>` endpoint’ini haqiqiy qisman yangilash (`partial update`) mantiqiga o‘tkazish: `player` va `points` ixtiyoriy, lekin kamida bittasi berilishi shart; berilgan maydonlar qiymati validatsiya qilinib, faqat o‘sha maydonlar bazada yangilanadi.

---

### 1-bosqich: RED — Faqat `player`, faqat `points`, ikkalasi ham va bo‘sh payload uchun test yozing

`tests/test_scores.py` fayliga `PATCH /scores/<int:score_id>` ning qisman yangilash holatlari bo‘yicha testlarni qo‘shing:

```python
# tests/test_scores.py (davomi)


@pytest.mark.parametrize(
    "patch_payload, expected_player, expected_points",
    [
        ({"player": "yangi_ali"}, "yangi_ali", 200),
        ({"points": 650}, "ali", 650),
        ({"player": "malika_new", "points": 900}, "malika_new", 900),
    ],
)
def test_patch_score_partially_updates_optional_fields(
    client, patch_payload, expected_player, expected_points
):
    created = client.post(
        "/scores", json={"player": "ali", "points": 200}
    ).get_json()
    score_id = created["id"]

    res = client.patch(f"/scores/{score_id}", json=patch_payload)

    assert res.status_code == 200
    assert res.get_json() == {
        "id": score_id,
        "player": expected_player,
        "points": expected_points,
    }


@pytest.mark.parametrize(
    "invalid_patch",
    [
        {},
        {"player": ""},
        {"player": "   "},
        {"points": "500"},
        {"points": False},
    ],
)
def test_patch_score_rejects_empty_or_invalid_partial_payload(client, invalid_patch):
    created = client.post(
        "/scores", json={"player": "jasur", "points": 300}
    ).get_json()
    score_id = created["id"]

    res = client.patch(f"/scores/{score_id}", json=invalid_patch)

    assert res.status_code == 400
    saved = Score.query.get(score_id)
    assert saved.player == "jasur"
    assert saved.points == 300

```

Testlarni ishga tushiring — hozir `PATCH` faqat `points` ni majburiy talab qiladi, shuning uchun `{"player": "yangi_ali"}` va `{}` testlari **yiqiladi (RED)**:

```bash
pytest
git add tests/test_scores.py
git commit -m "test(red): test partial updates for player and points in PATCH /scores/<id>"

```

---

### 2-bosqich: GREEN — `PATCH /scores/<int:score_id>` ni ixtiyoriy maydonlar bilan yangilang

`app/routes.py` ichidagi `update_score_points` (`patch_score`) funksiyasini `player` va `points` faqat so‘rovda kelsa tekshiradigan va yangilaydigan qilib o‘zgartiring:

```python
# app/routes.py
from flask import Blueprint, jsonify, request
from .models import Score, db

scores_bp = Blueprint("scores", __name__)


def _validate_player(player):
    if not player or not isinstance(player, str) or not player.strip():
        return None, "player is required"
    return player.strip(), None


def _validate_points(points):
    if isinstance(points, bool) or not isinstance(points, int):
        return None, "points must be an integer"
    return points, None


@scores_bp.post("/scores")
def create_score():
    payload = request.get_json(silent=True) or {}
    player, player_err = _validate_player(payload.get("player"))
    if player_err:
        return jsonify({"error": player_err}), 400

    points, points_err = _validate_points(payload.get("points"))
    if points_err:
        return jsonify({"error": points_err}), 400

    score = Score(player=player, points=points)
    db.session.add(score)
    db.session.commit()

    return jsonify(score.to_dict()), 201


@scores_bp.get("/scores")
def list_scores():
    scores = Score.query.order_by(Score.points.desc(), Score.id.asc()).all()
    return jsonify([score.to_dict() for score in scores]), 200


@scores_bp.get("/scores/<int:score_id>")
def get_score(score_id):
    score = db.session.get(Score, score_id)
    if score is None:
        return jsonify({"error": "score not found"}), 404

    return jsonify(score.to_dict()), 200


@scores_bp.put("/scores/<int:score_id>")
def replace_score(score_id):
    score = db.session.get(Score, score_id)
    if score is None:
        return jsonify({"error": "score not found"}), 404

    payload = request.get_json(silent=True) or {}
    player, player_err = _validate_player(payload.get("player"))
    if player_err:
        return jsonify({"error": player_err}), 400

    points, points_err = _validate_points(payload.get("points"))
    if points_err:
        return jsonify({"error": points_err}), 400

    score.player = player
    score.points = points
    db.session.commit()

    return jsonify(score.to_dict()), 200


@scores_bp.patch("/scores/<int:score_id>")
def patch_score(score_id):
    score = db.session.get(Score, score_id)
    if score is None:
        return jsonify({"error": "score not found"}), 404

    payload = request.get_json(silent=True) or {}
    has_player = "player" in payload
    has_points = "points" in payload

    if not has_player and not has_points:
        return jsonify({"error": "at least one of player or points is required"}), 400

    if has_player:
        player, player_err = _validate_player(payload.get("player"))
        if player_err:
            return jsonify({"error": player_err}), 400
        score.player = player

    if has_points:
        points, points_err = _validate_points(payload.get("points"))
        if points_err:
            return jsonify({"error": points_err}), 400
        score.points = points

    db.session.commit()
    return jsonify(score.to_dict()), 200


@scores_bp.delete("/scores/<int:score_id>")
def delete_score(score_id):
    score = db.session.get(Score, score_id)
    if score is None:
        return jsonify({"error": "score not found"}), 404

    db.session.delete(score)
    db.session.commit()
    return "", 204

```

Testlarni qayta ishga tushiring — barchasi **o‘tishi (GREEN)** kerak:

```bash
pytest
git add app/routes.py
git commit -m "feat(green): allow optional player and points updates in PATCH /scores/<id>"

```

---

### 3-bosqich: REFACTOR — `player` nomidagi bo‘shliqlarni qisman yangilashda ham tekshiring

`PATCH` orqali faqat `player` yuborilganda uning atrofidagi bo‘shliqlar olib tashlanishini test bilan mustahkamlang:

```python
# tests/test_scores.py (davomi)


def test_patch_score_trims_player_when_only_player_sent(client):
    created = client.post(
        "/scores", json={"player": "laylo", "points": 410}
    ).get_json()
    score_id = created["id"]

    res = client.patch(f"/scores/{score_id}", json={"player": "  laylo_pro  "})

    assert res.status_code == 200
    assert res.get_json() == {
        "id": score_id,
        "player": "laylo_pro",
        "points": 410,
    }

```

```bash
pytest
git add tests/test_scores.py
git commit -m "refactor: verify player whitespace trimming on partial PATCH"

```
**RankVault** `GET /scores` endpoint’iga **sahifalash** (`pagination`) uchun `limit` va `offset` query parametrlarini **TDD (RED → GREEN → REFACTOR)** sikli bilan qo‘shish: natijalar avval `Score.points.desc(), Score.id.asc()` tartibida saralanadi, so‘ng `offset` qator o‘tkazib yuborilib, `limit` ta yozuv qaytariladi.

---

### 1-bosqich: RED — `limit` va `offset` sahifalash hamda noto‘g‘ri qiymatlar uchun test yozing

`tests/test_scores.py` fayliga **triangulation** (`limit` va `offset` kombinatsiyalari), faqat `offset` berilgan holat, hamda manfiy/matn ko‘rinishidagi `limit` yoki `offset` uchun `400` testlarini qo‘shing:

```python
# tests/test_scores.py (davomi)


@pytest.mark.parametrize(
    "query_string, expected_players",
    [
        ("?limit=2&offset=0", ["sardor", "malika"]),
        ("?limit=2&offset=1", ["malika", "jasur"]),
        ("?limit=1&offset=2", ["jasur"]),
        ("?offset=2", ["jasur", "ali"]),
    ],
)
def test_get_scores_pagination_limit_and_offset(client, query_string, expected_players):
    entries = [
        {"player": "ali", "points": 100},
        {"player": "malika", "points": 500},
        {"player": "sardor", "points": 900},
        {"player": "jasur", "points": 300},
    ]
    for item in entries:
        client.post("/scores", json=item)

    response = client.get(f"/scores{query_string}")

    assert response.status_code == 200
    players = [row["player"] for row in response.get_json()]
    assert players == expected_players


@pytest.mark.parametrize(
    "bad_query",
    [
        "?limit=0",
        "?limit=-2",
        "?limit=abc",
        "?offset=-1",
        "?offset=xyz",
    ],
)
def test_get_scores_rejects_invalid_limit_or_offset(client, bad_query):
    response = client.get(f"/scores{bad_query}")

    assert response.status_code == 400

```

Testlarni ishga tushiring — `offset` hali qo‘llab-quvvatlanmaydi va manfiy `offset` uchun `200` qaytaradi, demak test **yiqiladi (RED)**:

```bash
pytest
git add tests/test_scores.py
git commit -m "test(red): add limit and offset pagination tests for GET /scores"

```

---

### 2-bosqich: GREEN — `limit` va `offset` parametrlarini `list_scores` ga qo‘shing

`app/routes.py` faylida musbat butun son `limit` (`greater than 0`) va manfiy bo‘lmagan butun son `offset` (`greater than or equal to 0`) ni parse qiluvchi umumiy yordamchi funksiya yozib, SQLAlchemy so‘roviga `.offset(...)` va `.limit(...)` qo‘llang:

```python
# app/routes.py
from flask import Blueprint, jsonify, request
from .models import Score, db

scores_bp = Blueprint("scores", __name__)


def _parse_non_negative_int(raw_value, name, minimum=0):
    if raw_value is None:
        return None, None
    try:
        value = int(raw_value)
    except (TypeError, ValueError):
        return None, f"{name} must be an integer"
    if value < minimum:
        return None, f"{name} must be at least {minimum}"
    return value, None


def _validate_player(player):
    if not player or not isinstance(player, str) or not player.strip():
        return None, "player is required"
    return player.strip(), None


def _validate_points(points):
    if isinstance(points, bool) or not isinstance(points, int):
        return None, "points must be an integer"
    return points, None


@scores_bp.post("/scores")
def create_score():
    payload = request.get_json(silent=True) or {}
    player, player_err = _validate_player(payload.get("player"))
    if player_err:
        return jsonify({"error": player_err}), 400

    points, points_err = _validate_points(payload.get("points"))
    if points_err:
        return jsonify({"error": points_err}), 400

    score = Score(player=player, points=points)
    db.session.add(score)
    db.session.commit()

    return jsonify(score.to_dict()), 201


@scores_bp.get("/scores")
def list_scores():
    limit, limit_err = _parse_non_negative_int(
        request.args.get("limit"), "limit", minimum=1
    )
    if limit_err:
        return jsonify({"error": limit_err}), 400

    offset, offset_err = _parse_non_negative_int(
        request.args.get("offset"), "offset", minimum=0
    )
    if offset_err:
        return jsonify({"error": offset_err}), 400

    query = Score.query.order_by(Score.points.desc(), Score.id.asc())
    if offset is not None:
        query = query.offset(offset)
    if limit is not None:
        query = query.limit(limit)

    scores = query.all()
    return jsonify([score.to_dict() for score in scores]), 200


@scores_bp.get("/scores/<int:score_id>")
def get_score(score_id):
    score = db.session.get(Score, score_id)
    if score is None:
        return jsonify({"error": "score not found"}), 404

    return jsonify(score.to_dict()), 200


@scores_bp.put("/scores/<int:score_id>")
def replace_score(score_id):
    score = db.session.get(Score, score_id)
    if score is None:
        return jsonify({"error": "score not found"}), 404

    payload = request.get_json(silent=True) or {}
    player, player_err = _validate_player(payload.get("player"))
    if player_err:
        return jsonify({"error": player_err}), 400

    points, points_err = _validate_points(payload.get("points"))
    if points_err:
        return jsonify({"error": points_err}), 400

    score.player = player
    score.points = points
    db.session.commit()

    return jsonify(score.to_dict()), 200


@scores_bp.patch("/scores/<int:score_id>")
def patch_score(score_id):
    score = db.session.get(Score, score_id)
    if score is None:
        return jsonify({"error": "score not found"}), 404

    payload = request.get_json(silent=True) or {}
    has_player = "player" in payload
    has_points = "points" in payload

    if not has_player and not has_points:
        return jsonify({"error": "at least one of player or points is required"}), 400

    if has_player:
        player, player_err = _validate_player(payload.get("player"))
        if player_err:
            return jsonify({"error": player_err}), 400
        score.player = player

    if has_points:
        points, points_err = _validate_points(payload.get("points"))
        if points_err:
            return jsonify({"error": points_err}), 400
        score.points = points

    db.session.commit()
    return jsonify(score.to_dict()), 200


@scores_bp.delete("/scores/<int:score_id>")
def delete_score(score_id):
    score = db.session.get(Score, score_id)
    if score is None:
        return jsonify({"error": "score not found"}), 404

    db.session.delete(score)
    db.session.commit()
    return "", 204

```

Testlarni qayta ishga tushiring — barchasi **o‘tishi (GREEN)** kerak:

```bash
pytest
git add app/routes.py
git commit -m "feat(green): add limit and offset query params to GET /scores"

```

---

### 3-bosqich: REFACTOR — `offset` umumiy yozuvlardan katta bo‘lganda bo‘sh ro‘yxat qaytishini tekshiring

`offset` bazadagi yozuvlar sonidan katta bo‘lganda `200 OK` va bo‘sh ro‘yxat `[]` qaytishini test bilan mustahkamlang:

```python
# tests/test_scores.py (davomi)


def test_get_scores_offset_beyond_total_returns_empty_list(client):
    client.post("/scores", json={"player": "ali", "points": 200})
    client.post("/scores", json={"player": "malika", "points": 400})

    response = client.get("/scores?offset=10&limit=5")

    assert response.status_code == 200
    assert response.get_json() == []

```

```bash
pytest
git add tests/test_scores.py
git commit -m "refactor: verify offset exceeding total count returns empty list"

```
