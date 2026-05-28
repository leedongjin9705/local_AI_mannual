# local_AI_mannual
로컬 AI를 사용해서 서로 다른 DB의 제품 id 맵핑하기


db에 벡터값 생성법

pip install psycopg2-binary -- db와 연결을 위함


아래 파일 생성

import psycopg2
from sentence_transformers import SentenceTransformer

print("AI 모델을 불러오는 중입니다... (최초 1회는 다운로드가 진행됩니다)")
# 한국어 처리에 탁월한 768차원 오픈소스 모델
model = SentenceTransformer('jhgan/ko-sroberta-multitask')

# 100번 서버에 있다면 아래 설정. 없으면 ssh 커널링
db_config = {
    'dbname': 'AI_TEST',     
    'user': 'AI_TEST',         
    'password': 'AI_TEST_###',     
    'host': '127.0.0.1',      
    'port': '5432'
}

try:
    conn = psycopg2.connect(**db_config)
    cursor = conn.cursor()

    # 선생님이 만드신 테이블 구조에 맞게 컬럼명 완벽 적용!
    cursor.execute("SELECT product_id, product_name FROM tb_od_product WHERE embedding_local IS NULL;")
    records = cursor.fetchall()
    
    print(f"총 {len(records)}개의 제품 데이터를 변환합니다. 시작!")

    count = 0
    for record in records:
        prod_id = record[0]
        prod_name = record[1]

        # 제품명(product_name) 텍스트를 768개의 숫자로 변환
        vector_value = model.encode(prod_name).tolist()

        # 변환된 값을 DB에 밀어 넣기
        update_query = """
            UPDATE tb_od_product 
            SET embedding_local = %s::vector 
            WHERE product_id = %s;
        """
        cursor.execute(update_query, (vector_value, prod_id))
        
        count += 1
        if count % 500 == 0: 
            print(f"... {count}건 처리 완료 ...")
            conn.commit()

    conn.commit()
    print("🎉 제품 데이터 임베딩 및 DB 업데이트가 완벽하게 끝났습니다!")

except Exception as e:
    print(f"에러 발생: {e}")
finally:
    if 'conn' in locals() and conn:
        cursor.close()
        conn.close()


커널링 하는법
cmd
ssh -R 5434:127.0.0.1:5434 dongjin@121.130.106.60
비밀번호 입력후 유지



아래 쿼리는 정확도 높은거 1개만 붙이는 쿼리.

     SELECT 
    od.product_id AS od_제품코드,
    od.product_name AS od_제품명,
    im.product_id AS 매칭된_im_제품코드,
    im.product_name AS 매칭된_im_제품명,
    ROUND((1 - (od.embedding_local <=> im.embedding_local))::numeric, 4)*100 AS 유사도_점수
FROM 
    tb_od_product od
CROSS JOIN LATERAL (
    SELECT 
        product_id, 
        product_name, 
        embedding_local
    FROM 
        tb_im_product
    ORDER BY 
        od.embedding_local <=> embedding_local -- 코사인 거리가 가장 가까운 순으로 정렬
    LIMIT 1 -- 정확히 1등(1개)만 뽑아옴
) im;


