Pessimistic lock : record 수정 시도시 선 잠금 후 수행(InnoDB default)

Optimistic lock : record 선 수정 후 충돌이 발생햇는지 확인. 문제가 잇을 시 rollback
- https://stackoverflow.com/questions/17431338/optimistic-locking-in-mysql