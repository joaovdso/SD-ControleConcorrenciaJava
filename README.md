# SD-ControleConcorrenciaJava

Análise Comparativa entre Carro.java e CarroLock.java
1. Carro.java (uso de Semaphore)

O programa utiliza um Semaphore com 10 permissões, representando o número de vagas disponíveis no estacionamento:

private static Semaphore estacionamento = new Semaphore(10);


Cada thread chama acquire() para ocupar uma vaga e release() para liberá-la. Como o semaphore é static, o recurso é realmente compartilhado entre todas as threads.

Resultado:
Somente 10 carros podem acessar simultaneamente o estacionamento, enquanto os demais aguardam. A implementação está correta para simular um recurso limitado.

2. CarroLock.java (uso de ReentrantLock)

O programa utiliza um ReentrantLock, porém da seguinte forma:

private Lock estacionamento = new ReentrantLock();


Como o lock não é static, cada thread cria seu próprio lock. Isso anula totalmente a ideia de concorrência, pois:

Não há compartilhamento do recurso.

Nenhuma thread bloqueia outra.

Todas entram “ocupando vaga” ao mesmo tempo.
