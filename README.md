# SD-ControleConcorrenciaJava

Análise Comparativa entre Carro.java e CarroLock.java
1. Carro.java – Controle por Semaphore

O programa utiliza um Semaphore com 10 permissões, representando as vagas do estacionamento:

private static Semaphore estacionamento = new Semaphore(10);


Cada thread (carro) chama:

acquire() para tentar ocupar uma vaga;

release() para liberá-la após o uso.

Como o semaphore é estático, todas as threads realmente compartilham o mesmo recurso. Assim, no máximo 10 carros entram simultaneamente, enquanto os demais aguardam.
A implementação é correta e representa fielmente um recurso limitado.

2. CarroLock.java – Controle por ReentrantLock

O programa usa um ReentrantLock, porém de forma individual:

private Lock estacionamento = new ReentrantLock();


Cada thread cria seu próprio lock, o que causa os seguintes problemas:

O lock não é compartilhado entre os carros.

Não existe disputa real pelo recurso.

Todas as threads entram simultaneamente sem qualquer bloqueio.

O programa não limita vagas nem controla concorrência.

Para funcionar corretamente, o lock teria de ser static e deveria existir um contador de vagas manual, já que ReentrantLock não controla quantidade de permissões.

3. Conclusão

Carro.java implementa corretamente o controle de acesso concorrente usando Semaphore, simulando um estacionamento real com limite de vagas.

CarroLock.java não controla concorrência, pois cada thread possui seu próprio lock. O recurso não é compartilhado e não há limitação de acesso.

Assim, para esse tipo de problema (recurso limitado), o uso de Semaphore é a solução adequada.
