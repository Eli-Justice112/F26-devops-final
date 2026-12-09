This project uses docker and ansible to deploy a url shortener to a google cloud vm


Build Docker
    -docker build -t url-shortener .
    -docker run -d -name url-shortener 3000:3000 url-shortener

Ansible
    -ansible-galaxy collection install community.docker

Run playbook on vm
    -ansible-playbook -i inventory.ini deploy.yml

Testing
    -test 1
        -curl -i http://localhost:3000/

    -test 2 and 3 (run twice)
        -curl -i http://localhost:3000/api/shorten -H 'Content-Type: application/json -d '{"url":"http://example.com"}'

    -test 4
        -curl -i http://localhost:3000/a553d6

    -test 5
        -curl -i -X POST http://localhost:3000/api/shorten -H 'Content-Type: application/json' -d '{"url":"not-a-url"}'

I used ai to help me solve some ansible issues and ssh key problems. Also helped solve my testing input (-X POST) problem by removing it and simplifying the request.