# 🚀 Guia de Sobrevivencia Dominio do Terminal (CLI)
Este repertorio foi criado parte da diciplina de **Sistemas Operacionas**, ultilizando o simulador    [Terminal Master](/) para patricar comandos essenciais do Windows e Linux.

...

## 📖Introdução 
A Interface de linha de comando (CLI) é uma ferramenta poderosa que permite interagir com o núcleo do sistema operacional. Dominar esses comandos é fundamental para automoção de tarefas, administração de servidores e desenvolvimento de sofwware.

...

## 📚Comandos Aprendidos 

Abaixo, apresento a lista dos princípais comandos praticados durante o treinamento genificado:

| Comando | Descrição | Sistema | Exemplo |
| :--- | :--- | :--- | :--- |
| `pwd` | `Exibe o diretório atual (Caminho completo)` | `Linux` | `pwd` |
| `cd` | `Altera o diretório de trabalho (Navegação)` | `Ambos` | `cd /home/usuario/documentos` |
| `ls` | `Lista os arquivos e diretórios` | `Linux` | `ls -la` |
| `dir` | `Lista os arquivos e diretórios` | `Windows` | `dir C:\Windows` |
| `mkdir` | `Cria um novo diretório (pasta)` | `Ambos` | `mkdir nova_pasta` |
| `touch` | `Cria um arquivo vazio ou atualiza a data de modificação` | `Linux` | `touch arquivo.txt` |
| `type` | `Lê o arquivo (Win) ou exibe o tipo do comando (Lin)` | `Ambos (usos diferentes)` | `type log.txt (Win) ou type ls (Lin)` |
| `cat` | `Lê e exibe o conteúdo de um arquivo inteiro no terminal` | `Linux` | `cat readme.txt` |
| `grep` | `Busca por palavras ou padrões de texto específicos` | `Linux` | `grep "ERRO" logs.txt` |
| `chmod` | `Altera as permissões de acesso de arquivos ou diretórios` | `Linux` | `chmod 755 script.sh` |
| `ps aux` | `Lista detalhadamente os processos em execução no momento` | `Linux` | `ps aux` |
| `find` | `Busca arquivos e diretórios em toda a estrutura do sistema` | `Linux` | `find . -name "*.enc"` |
| `\| (pipe)` | `Encadeia comandos (pega o resultado de um e joga no próximo)` | `Ambos` | `ps aux \| grep admin` |
| `ip addr` | `Exibe o estado das interfaces de rede e endereços IP` | `Linux` | `ip addr show` |
| `rm` | `Remove (deleta) arquivos ou diretórios` | `Linux` | `rm error.log ou rm -rf pasta/` |
| `cp` | `Copia arquivos ou diretórios para outro local` | `Linux` | `cp arquivo.txt backup.txt` |
| `mv` | `Move ou renomeia arquivos e diretórios` | `Linux` | `mv antigo.txt novo.txt` |
| `echo` | `Imprime um texto na tela ou insere em um arquivo` | `Ambos` | `echo "Sistema normal" > decoy.log` |
| `ping` | `Testa a conectividade de rede com outro computador ou site` | `Ambos` | `ping 8.8.8.8` |
| `sudo` | `Executa comandos com privilégios de administrador (root)` | `Linux` | `sudo systemctl restart nginx` |
| `nano` | `Editor de texto simples e direto no terminal` | `Linux` | `nano index.html` |
| `tail` | `Exibe as últimas linhas de um arquivo (ótimo para ler logs)` | `Linux` | `tail -f access.log` |
| `df` | `Mostra o espaço livre e ocupado nos discos/partições` | `Linux` | `df -h` |
| `systemctl` | `Inicia, para, reinicia ou verifica o status de serviços` | `Linux` | `systemctl status nginx` |
| `clear` | `Limpa toda a tela do terminal (no Windows usa-se cls)` | `Linux` | `clear` |

...

## Dica de ouro
Pessoalmente o mais útil que achei para o dia a dia e que chamou minha atenção foi o ip addr por conta de dar para ver os ips e acesso a controle da minha rede