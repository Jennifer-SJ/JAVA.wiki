| 特性       | PostgreSQL               | MySQL                       |
| -------- | ------------------------ | --------------------------- |
| 是否支持数组类型 | ✅ 原生支持 `int[]`, `text[]` | ❌ 不支持                       |
| 列表存储方式   | 数组字段                     | JSON、字符串、子表模拟               |
| 查询元素是否存在 | 支持 `ANY(array)`          | 需用 `JSON_CONTAINS()` 或 LIKE |
| 索引支持     | ✅ GIN 索引                 | ❌ 仅 JSON 字段可函数索引（8.0+）      |
| 性能与灵活性   | ✅ 高                      | ⚠️ 低，需绕路                    |


分库分表（Sharding）是一种**水平扩展（scale-out）**手段，把原本单库单表放不下的数据，按某种规则拆成多库多表，从而：
解决单库性能瓶颈（连接数、磁盘、CPU）
解决单表容量瓶颈（行数、索引大小）
解决并发写入热点

常见的拆分方式
| 方式            | 说明        | 优点   | 缺点            |
| ------------- | --------- | ---- | ------------- |
| **按范围 Range** | 按时间、ID 区间 | 实现简单 | 热点集中，尾部压力大    |
| **按哈希 Hash**  | 对分片键取模    | 数据均匀 | 扩容需迁移，跨范围查询困难 |
| **按一致性哈希**    | 减少扩容迁移量   | 平滑扩容 | 实现复杂          |
| **按目录/映射表**   | 额外维护一张路由表 | 灵活   | 引入单点，需高可用     |



CREATE TABLE IF NOT EXISTS db_label_task (
    id                  VARCHAR(64) NOT NULL,
    name                VARCHAR(64) NOT NULL,
    project_id          VARCHAR(64) NOT NULL,
    batch_task_id       VARCHAR(64) NOT NULL,
    status              VARCHAR(64) NOT NULL,
    sample_statistic    BIGINT[] DEFAULT '{0,0}'::BIGINT[],
    frame_id_idx        BIGINT DEFAULT '-1'::INTEGER,
    start_at            BIGINT NOT NULL,
    update_at           BIGINT DEFAULT '0'::INTEGER,
    partition_id        INTEGER
) partition by range (partition_id);

create table if not exists db_label_task_20240101 partition of db_label_task for values from (20230701) to (20240101);
***

