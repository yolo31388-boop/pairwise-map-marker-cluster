# pairwise-map-marker-cluster

## 领域

应用开发

## 主题

地图标记聚合与点击归属

## 说明

聚合按全量归组、视角按返回恢复、点击按命中顺序。

## 目录

- `mobile/__init__.py`
- `mobile/markercluster.py`：15 个待实现函数，当前全部抛出 `NotImplementedError`
- `tests/test_markercluster.py`：15 个参数化用例
- `conftest.py`：把仓库根目录加入 `sys.path`

## 运行

```bash
python -m pytest -q
```

初始状态：15 个用例全部失败。
