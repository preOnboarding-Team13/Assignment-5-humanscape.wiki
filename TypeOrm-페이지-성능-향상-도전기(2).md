# 📓 TypeOrm 페이지 성능 향상 도전기(2)

요번 과제에서 최근 일주일 내에 업데이트 된 임상정보 리스트를 불러오는 것을 pagination 기능을 붙여서 하라는 조건이 있어서, 지난 과제에서 다짐했듯 라이브러리 없이 사용해보기로 했습니다. 그래서 요번에는 라이브러리 없이 cursor pagination을 하는 방법을 작성해보도록 하겠습니다.

<br>  


## 👨‍🚀 cursor pagination

<br> 

저희는 임상정보를 clob 데이터 타입을 사용해서 저장하기로 했습니다. sqlite에는 `json_each`라는 함수가 있는데 이것을 사용하면 해당 컬럼의 json 데이터 값을 반환합니다. 하지만 TypeOrm은 `json_each`를 지원해주지 않기 때문에 TypeOrm의 Query 메소드를 사용하여 직접 작성하기로 했습니다. 페이징으로 내보내줄 데이터는 총 데이터 수를 담은 `count`, 임상정보 데이터를 담은 `data`, 커서 정보를 담고있는 `cursor`로 하기로 했습니다. 클라이언트에서는 `cursor`를 이용하여 이전의 데이터, 이후의 데이터를 가지고 올 수 있습니다.  

<br> 

다음은 총 데이터 수를 가져오기 위한 `count` 쿼리입니다.

```javascript
// 총 데이터 수 쿼리
const count: number = (
	await this.query(`
            SELECT count(value) as count
            FROM updatedTrialBundles, json_each(weekly)
            WHERE DATE(createdAt) = date('now')`)
	)[0].count;
```

<br> 

다음은 총 데이터 수를 가져오기 위한 `count` 쿼리입니다.

<br> 

```sql
SELECT count(value) as count
FROM updatedTrialBundles, json_each(weekly)
WHERE DATE(createdAt) = date('now')
```

<br> 

다음은 페이징 데이터를 가져오기 위한 쿼리입니다. `cursor`에 따라 처리해야 할 것들이 많아서 쿼리가 길어지게 됐습니다. 예를들어 `afterCursor`같은 경우에는 `cursor`가 없을 때랑 쿼리문이 비슷하지만, `beforeCursor`의 경우에는 `ASC` 정렬을 수행하고 다시 `DESC` 정렬을 수행해야 원하는 순서로 데이터가 나오기 때문에 쿼리가 조금 다릅니다.

<br> 

```javascript
			let query = `
                SELECT value           
                FROM updatedTrialBundles, json_each(weekly)
				WHERE DATE(createdAt) = date('now')`;

			if (cursor != undefined) {
				if (cursor.includes("after")) {
					query =
						query +
						`AND json_extract(json_each.value, '$.trial_id') < '${afterDecode(
							cursor
						)}'`;
				}
			}

			query =
				query +
				`ORDER BY json_extract(json_each.value, '$.trial_id') DESC 
                LIMIT ${pageSize}`;

			if (cursor != undefined) {
				if (cursor.includes("before")) {
					const subquery = `
                        SELECT value
				        FROM updatedTrialBundles, json_each(weekly)
				        WHERE DATE(createdAt) = date('now')
                        AND json_extract(json_each.value, '$.trial_id') > '${beforeDecode(
							cursor
						)}'
                        ORDER BY json_extract(json_each.value, '$.trial_id') ASC
                        LIMIT ${pageSize}`;

					query = `
                        SELECT sub.value
                        FROM (${subquery}) as sub 
                        ORDER BY json_extract(sub.value, '$.trial_id') DESC`;
				}
			}
```


<br> 

다음은 해당 데이터 이후의 값이 존재하는지 검사하는 쿼리입니다. 페이징을 할 때 다음에 데이터가 존재하는 경우 `cursor`를 생성합니다. 만약 없다면 null로 반환되게 됩니다.

<br> 


```javascript
			// 해당 데이터 이후의 값이 존재하는가?
			const afterExists: number = (
				await this.query(`
                    SELECT EXISTS (
                        SELECT value
                        FROM updatedTrialBundles, json_each(weekly)
                        WHERE json_extract(json_each.value, '$.trial_id') <'${
							pageData[pageData.length - 1].trial_id
						}' 
                        AND DATE(createdAt) = date('now')) AS success`)
			)[0].success;

			// 해당 데이터 이전의 값이 존재하는가?
			const beforeExists: number = (
				await this.query(`
                    SELECT EXISTS (
                        SELECT value
                        FROM updatedTrialBundles, json_each(weekly)
                        WHERE json_extract(json_each.value, '$.trial_id') >'${pageData[0].trial_id}'
                        AND DATE(createdAt) = date('now')) AS success`)
			)[0].success;
```


<br> 

저번 과제에서 트랜잭션 처리를 간과하여, 요번에는 트랜잭션 처리를 해주었습니다. 제가 짠 페이징 쿼리는 select 쿼리를 4번 수행하게 되는데 각각의 select 수행시 혹시라도 다른 쿼리문에 의해 데이터가 변경되는 것을 막기 위해서 트랜잭션 처리를 하였습니다.

<br> 

```javascript
@EntityRepository(UpdatedTrialBundles)
export class SearchPageRepository extends Repository<UpdatedTrialBundles> {
	async trialsList(cursor: string, pageSize: number) {
		const queryRunner = getConnection().createQueryRunner();

                ...

		try {
			await queryRunner.startTransaction();

                        .....query

			await queryRunner.commitTransaction();
			return pagingResult;
		} catch (err) {
			queryRunner.rollbackTransaction();
			return pagingResult;
		} finally {
			queryRunner.release();
			return pagingResult;
		}
	}
}
```


