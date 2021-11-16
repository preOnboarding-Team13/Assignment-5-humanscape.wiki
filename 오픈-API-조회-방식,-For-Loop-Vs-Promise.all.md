요청 url = http://apis.data.go.kr/1352159/crisinfodataview/list

오픈 API 조회 로직
1. 최초 요청 후, totalItems 를 파악하여, 50개씩 1페이지를 계산하여, 총 페이지 개수 -1 만큼 
Http 요청을 반복문을 통해서 요청한다.
```
// 최초 요청
let allData = information.data[dataKey];

const totalCount = information.data[config.params.totalCount];
const pageSize = information.data[config.params.numOfRows];
const maxPage = Math.ceil(totalCount / pageSize);

// 2 page ~ maxPage
for (let pageNo = 2; pageNo <= maxPage; pageNo++) {
	config.params.pageNo = pageNo;
	information = await lastValueFrom(
		this.httpService.get(url, config)
	);
	const items = information.data[dataKey];
	allData = [...allData, ...items];
}
```
요청 결과, 약 130번의 요청을 햇으며, 0.5~1초 단위로 Http 요청을 반복한다.
totalItems 의 개수가 증가 할수록 총 요청할 페이지수가 증가하여, Http 요청 횟수가 증가하고, 배치 시간이 비례하여 증가한다.

해당 테스트 결과, totalItems 개수에 따라, 배치 시간이 비례하여 증가 하는 문제점에 대한 대안으로,
Promise.all 활용에 대해 고민한 결과,
ex) totalItems 가 100만건이라면, 총 2만건의 Http 요청을 Promise.all 을 통해 요청할 경우, 오픈 API 서버의 트래픽 과부하로 문제가 발생하거나,
Ping of death 공격으로 오인하여, IP 혹은, 엑세스토큰 차단 당할 수 있기 때문에, For Loop 을 쓰기로 결정하였습니다.


